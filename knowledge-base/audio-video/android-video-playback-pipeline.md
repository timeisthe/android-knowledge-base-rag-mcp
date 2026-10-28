---
category: 音视频/多媒体开发
created_at: '2026-10-28'
description: 用小白版与专业版串起读取、解封装、解码、Surface/BufferQueue、三种渲染路径、系统合成、PCM 音频与 PTS 同步，附
  andruid-ott 源码映射、API 17 边界和官方来源。
difficulty: beginner
research_date: '2026-10-26'
subcategory: Android 播放原理
tags:
- Android
- 音视频
- 视频播放
- MediaCodec
- MediaExtractor
- Surface
- SurfaceHolder
- BufferQueue
- SurfaceTexture
- OpenGL
- SurfaceFlinger
- AudioTrack
- 音画同步
- PTS
- IJK
- 双重解释
title: Android 视频播放全链路：从第一性原理到项目源码
type: article
updated_at: '2026-10-28'
---

# Android 视频播放全链路：从第一性原理到项目源码

<span id="android-video-playback-overview" class="kb-anchor-offset"></span>

## 阅读范围与核心模型

本文整理于 2026-10-28，依据 2026-10-26 对 Android 官方文档、AOSP、AndroidX Media3 和 andruid-ott 源码的查阅。采用双重解释法：每个环节先用“小白版”解释为什么需要它，再用“专业版”说明数据、对象、API、线程与边界。

统一示例：播放一个未加密的 MP4，视频为 1920×1080、30fps、H.264，音频为 AAC；设备显示刷新率为 60Hz。普通 PCM 音频输出和常见 Surface 显示路径是主线；DRM、音频直通、offload、tunneling 只说明差异，不展开全部实现。

证据边界：通用原理由官方文档和源码支撑；项目映射是 2026-10-26 的源码快照，不代表所有场景都使用同一实现，也没有做真机、音画同步精度或性能验证。AOSP master、Media3 release 链接随分支演进，不是某台电视对应系统版本的逐行证明。

播放的核心是：把压缩字节还原成图像和声音，通过系统通路输出，并让它们在正确的时间出现。只知道类名还不够，必须始终追问“数据是什么、谁生产、谁消费、何时交接、何时呈现”。

```text
文件 / 网络数据
    ↓ 读取、缓存
解封装：轨道信息、压缩样本、时间戳
    ├── H.264 → 视频解码 → 图像缓冲区 → Surface / BufferQueue
    │                                  ├── SurfaceView 显示路径
    │                                  └── SurfaceTexture → 纹理 / OpenGL 路径
    │                                               ↓
    │                                  SurfaceFlinger / HWC → 显示硬件 → 屏幕
    └── AAC → 音频解码 → PCM → AudioTrack → 系统音频通路 → 扬声器

播放时钟与调度：根据 PTS、音频播放进度、输出延迟和刷新节奏协调呈现
```

该图表达职责，不要求所有播放器依次调用相同的 Java 类。系统 MediaExtractor、Media3 Extractor 和 FFmpeg 解封装模块是不同实现。

<span id="video-first-principles" class="kb-anchor-offset"></span>

## 1. 第一性原理：屏幕与扬声器最终需要什么

**小白版**

屏幕不认识 MP4，也不认识 H.264。它最终需要每个位置在某个时刻应该显示的颜色与亮度。扬声器不认识 AAC，它需要随时间变化的电信号驱动振膜。

因此播放器必须完成三件事：还原内容、交给输出系统、安排出现时间。前两件完成但第三件错误，仍可能出现快放、卡顿和嘴型不对。

**专业版**

视频是按时间呈现的图像序列；音频是按采样率输出的采样序列。

| 参数 | 含义 |
| --- | --- |
| 1920×1080 | 一幅图像的像素尺寸 |
| 30fps | 平均每秒呈现 30 幅视频画面 |
| 60Hz | 显示屏每秒刷新约 60 次 |
| 48kHz | 每个音频声道每秒有 48000 个采样点 |
| 双声道 | 每个采样时刻包含左、右两个声道的数据 |

30fps 视频在稳定的 60Hz 显示节奏下，一幅画面可以维持两个刷新周期；屏幕刷新两次不需要解码两幅新画面。可变帧率和刷新率匹配不佳时，呈现节奏还会更复杂。

假设使用 RGBA、每像素 4 字节：

```text
1920 × 1080 × 4 = 8,294,400 字节 / 帧
每秒 30 帧约为 249 MB / 秒
```

这是解释数量级的估算。实际视频缓冲区常用 YUV 等格式，可能还有行对齐、平铺或厂商压缩布局。编码减少存储和传输成本，解码恢复可用于播放的图像与声音；有损编码的解码结果不保证与采集原始数据逐位相同。

<span id="video-source-and-cache" class="kb-anchor-offset"></span>

## 2. 读取与缓存：得到的是字节，还不是画面

**小白版**

先把包裹运来。文件来自磁盘，网络视频来自服务器。运输速度可能波动，所以先准备一些数据，避免消费时突然没货。

**专业版**

此阶段负责打开资源、读取字节、缓存、重试、超时和按需跳转。它还没有把视频解码成图像。

| API / 组件 | 作用 |
| --- | --- |
| ContentResolver.openFileDescriptor() | 通过内容 URI 获取文件访问入口 |
| FileDescriptor | 描述打开的文件资源 |
| MediaExtractor.setDataSource() | 给系统解封装器设置数据源 |
| MediaPlayer.setDataSource() | 给完整播放器设置数据源 |
| Media3 DataSource | 抽象本地文件、HTTP 等读取方式 |

HLS、DASH 通常先读取播放清单，选择轨道与清晰度，再下载媒体分片。清单描述结构、地址和可选表示，本身不是视频画面。

“缓存”要区分层次：网络/媒体缓存抵御下载波动；解码队列协调编解码处理；图形 BufferQueue 协调已生成画面的生产与消费。它们不是一个无限大的队列。

<span id="video-demux-and-format" class="kb-anchor-offset"></span>

## 3. 解封装：从 MP4 分出音视频轨道、样本和时间戳

**小白版**

MP4 是带目录的包裹。解封装负责拆包、找出视频和音频，并读取“什么时候播放”的说明。拆包不等于解压内容。

**专业版**

容器、轨道、编码格式和样本分别是：

```text
MP4：容器
├── 视频轨道：使用 H.264 编码
├── 音频轨道：使用 AAC 编码
└── 轨道参数、索引、时间信息等元数据
```

一个压缩样本通常对应视频访问单元或一段编码音频，不能把任意读取到的一块网络字节直接当作一帧交给解码器。

| MediaExtractor API | 作用 |
| --- | --- |
| getTrackCount() | 查询轨道数量 |
| getTrackFormat(index) | 获取轨道的 MediaFormat |
| selectTrack(index) | 选择需要读取的轨道 |
| readSampleData(buffer, offset) | 读取当前压缩样本 |
| getSampleTrackIndex() | 判断样本属于哪条轨道 |
| getSampleTime() | 读取呈现时间戳，单位微秒 |
| advance() | 前进到下一个样本 |
| seekTo(timeUs, mode) | 定位到指定时间附近的同步样本 |
| release() | 释放解封装器资源 |

MediaFormat 描述 MIME、宽高、采样率、声道数以及编解码初始化数据等。H.264 的 SPS/PPS 可先理解为“读正文前需要的编码参数”。MediaExtractor 返回的轨道格式可包含 csd-0、csd-1 等数据；它们随 configure 传入 MediaCodec 时，通常由框架在启动时提交，不应再无条件重复手动提交。

这一阶段的输出仍是 H.264/AAC 等压缩数据，不是 Bitmap，也不是 PCM。

<span id="video-codec-and-buffers" class="kb-anchor-offset"></span>

## 4. 解码：把压缩描述还原为画面

**小白版**

压缩视频不一定为每一帧保存完整照片。相邻画面往往很像，编码器会利用空间和时间上的重复。解码器按编码规则和参考画面恢复图像。

把解码器看成加工机器：取得输入盒子、装入压缩数据、交给机器、接收输出、使用后归还盒子。有限的盒子重复利用，避免每帧不断分配内存。

**专业版**

MediaCodec 提供低层编解码接口。解码模式下输入通常为压缩数据，输出为原始图像或 PCM。Surface 输出能避免应用层把完整视频帧映射或复制到 Java ByteBuffer，通常更适合播放。

以下只演示初始化关系，不是完整播放器：

```kotlin
val decoder = MediaCodec.createDecoderByType(videoMime)
decoder.configure(videoFormat, outputSurface, null, 0)
decoder.start()
```

videoFormat 提供输入格式；outputSurface 指定画面去向；null 表示示例不使用 MediaCrypto；0 表示这里按解码模式配置。

创建解码器还可结合 MediaCodecList、MediaCodecInfo 查询能力，并按名称创建。仅知道支持 video/avc 不够，还要考虑分辨率、profile、level、位深、所需特性和设备实现。

| API | 作用 |
| --- | --- |
| dequeueInputBuffer() | 取得可写入的输入缓冲区索引 |
| getInputBuffer() | 获取输入 ByteBuffer，API 21+ |
| queueInputBuffer() | 提交有效样本、大小、PTS 和标志 |
| dequeueOutputBuffer() | 获取输出索引及 BufferInfo |
| getOutputFormat() | 获取实际输出格式 |
| releaseOutputBuffer() | 归还输出控制权，并决定是否提交至 Surface |
| MediaCodec.Callback | 以异步事件方式通知输入、输出、格式变化和错误 |
| flush() / stop() / release() | 分别处理清空状态、结束会话和释放资源，适用状态不同 |

同步接口仍可能驱动内部异步执行的解码器。参考帧和重排序可能使输入输出不即时一一对应，不能强制“喂一个输入，必须立刻拿到一个输出”。

使用 Surface 输出时，业务代码一般不通过 getOutputBuffer() 读取完整图像像素，而是处理输出索引和元信息：

```kotlin
decoder.releaseOutputBuffer(outputIndex, true)
```

表示将输出交给配置好的 Surface；传 false 则不呈现该输出。这里 release 不是销毁解码器，也不意味着立刻清空图像内存。长期不归还输出可能导致后续处理堵塞。

软件解码主要由 CPU 执行软件实现；硬件解码通常使用专用媒体硬件。硬解不等于 GPU 渲染，MediaCodec 也不保证选中硬件实现。

解码顺序和呈现顺序可能不同。例如存在 B 帧时，参考关系可要求先解码后来才显示的画面。

<span id="surface-bufferqueue-handoff" class="kb-anchor-offset"></span>

## 5. Surface 与 BufferQueue：为什么需要专门的画面通道

**小白版**

屏幕还在读上一帧时，解码器可能已经在生成下一帧。若双方随意读写同一块内存，就会互相干扰。因此需要多块图像内存轮换、交接规则和可用性通知。

Surface 是生产者交付画面的入口；BufferQueue 协调图像内存的流转；真正的像素内容保存在图形缓冲区中。

**专业版**

| 对象 | 角色 |
| --- | --- |
| 图形缓冲区 | 保存图像内容的原生内存资源 |
| Surface | 生产者访问输出通道的句柄/接口，不是 View、图片或解码器 |
| BufferQueue | 协调生产者与消费者之间的缓冲区交接和复用 |
| 生产者 | 例如解码器、OpenGL 渲染器 |
| 消费者 | 例如 SurfaceTexture 或显示合成相关组件 |
| Gralloc / 图形分配器 | 根据尺寸、格式、用途等分配适合设备的图形内存 |
| Fence | 表达异步硬件工作的完成与资源可用关系 |

典型交接如下，底层名称不是业务层必须直接调用的 API：

```text
生产者 dequeueBuffer：取得可写缓冲区
    ↓ 写入图像
生产者 queueBuffer：提交缓冲区
    ↓
消费者 acquireBuffer：取得可用图像
    ↓ 读取、采样或用于显示
消费者 releaseBuffer：归还，之后可以复用
```

BufferQueue 本身通过句柄传递缓冲区，不复制整帧像素。但后续转换、GPU 绘制或其他处理仍可能产生新的图像，不能据此宣称整条播放链路绝对零拷贝。

Fence 解决 CPU、GPU、解码和显示硬件之间的异步完成问题。提交命令不等于硬件已经执行完；Java 锁本身不能替代这种硬件完成信号。

缓冲区数量有限，且按配置和需求分配，不应背诵成“永远恰好三个”。消费者慢时，可能造成生产者等待或显示路径丢弃过时帧，具体行为取决于版本和配置。

Surface 往往从消费者一侧创建，再交给生产者：

```kotlin
val surfaceTexture = SurfaceTexture(textureId)
val decoderSurface = Surface(surfaceTexture)
```

第二行不复制图像；AOSP JNI 实现会取得 SurfaceTexture 对应的 IGraphicBufferProducer，再据此创建 native Surface。连接关系由“接收方提供地址”建立，图像则从生产者流向消费者。仅保留 Surface 包装对象，也不能保证消费者永远存活。

<span id="surfaceholder-display-paths" class="kb-anchor-offset"></span>

## 6. 三种显示路径，以及 SurfaceHolder 的职责

**小白版**

收到视频画面后，可以直接交给系统作为视频图层显示，也可以把它作为界面纹理，或者先用 GPU 加工再显示。

SurfaceHolder 是 SurfaceView 的管理接口，告诉应用它背后的输出目标什么时候创建、变化和失效；它不负责解码，也不额外存一份视频画面。

**专业版**

| 方案 | 概念路径 | 特点 |
| --- | --- | --- |
| SurfaceView | 解码器 → 视频 Surface/独立图层 → 系统合成 → 屏幕 | 普通视频播放常可减少开销，有利于精确呈现、HDR、安全输出等设备能力 |
| TextureView | 解码器 → Surface → SurfaceTexture → UI 渲染 → 应用窗口 → 系统合成 | 便于融入普通 View 的变换与合成，但可能增加处理成本 |
| 自定义 OpenGL | 解码器 → Surface A → SurfaceTexture → GL 绘制 → Surface B → 系统合成 | 适合需要自定义图像处理的场景，要管理线程、资源和节奏 |

现代 Android 的具体 BufferQueue/SurfaceControl 等内部实现会演进；这里描述稳定的职责模型，不把某个旧版本的进程拓扑当作所有版本的固定实现。

SurfaceView 的 Surface 与 View 对象有不同生命周期：

| SurfaceHolder.Callback | 意义 |
| --- | --- |
| surfaceCreated() | 底层目标已创建，应用可以协调连接 |
| surfaceChanged() | 尺寸、格式等变化，按需要更新 |
| surfaceDestroyed() | 即将失效，需要协调停止使用旧目标 |

MediaPlayer.setDisplay(holder) 使用 Holder 背后的 Surface；MediaPlayer.setSurface(surface) 则直接接收 Surface。它们是设置输出目标的不同入口，不要求一起调用。

TextureView 使用 SurfaceTextureListener。通常在 onSurfaceTextureAvailable() 中构造 Surface 并绑定播放器；框架负责 TextureView 的纹理消费与 UI 绘制，业务层一般不需要自己逐帧 updateTexImage()。

SurfaceView 通常应优先用于普通播放；TextureView 的实际价值取决于界面变换、旧版本动画兼容等需求。不能把“SurfaceView 无法做任何变换”当作永久结论。部分 TV 的 UI 分辨率低于面板分辨率时，显示路径还会影响实际视频输出能力。

<span id="surfacetexture-opengl-egl" class="kb-anchor-offset"></span>

## 7. OpenGL 路径：接收画面的 Surface 与显示结果的 Surface 是两个目标

**小白版**

先把视频画面送到加工台，再把加工结果送去显示。接收原片的通道与输出成片的通道不同。

SurfaceTexture 让 GPU 能读取收到的画面；OpenGL 描述怎样绘制；EGL 把绘制环境连接到输出目标；GLSurfaceView 帮忙管理 GL 线程和 EGL 环境。

**专业版**

```text
创建外部纹理 textureId
    ↓
SurfaceTexture(textureId)
    ↓
Surface A，交给解码器
    ↓ 新画面提交
onFrameAvailable()
    ↓ 请求 GL 绘制
GL 线程 updateTexImage()、getTransformMatrix()
    ↓ Shader 采样纹理并绘制
EGL 窗口目标 / Surface B
    ↓ eglSwapBuffers()
系统合成与显示
```

| 对象 / API | 作用与边界 |
| --- | --- |
| textureId | GL 对象标识，不是像素数组或可解引用的内存地址 |
| onFrameAvailable() | 通知有新图像可用，不代表已经上屏 |
| updateTexImage() | 更新到图像流的较新画面，关联外部纹理；可能跳过中间图像，不保证每次严格消费一帧 |
| getTransformMatrix() | 获取该图像对应的纹理采样变换，处理裁剪、方向等关系 |
| GL_TEXTURE_EXTERNAL_OES | 用于外部图像的纹理目标，不等同普通 GL_TEXTURE_2D |
| samplerExternalOES | Shader 中采样外部图像的类型 |
| EGLContext | 保存 GL 状态与资源环境 |
| EGLSurface | EGL 中的绘制目标，不等同 Android Surface 的 Java 类型 |
| eglMakeCurrent() | 将上下文与绘制目标绑定到当前线程 |
| eglSwapBuffers() | 提交窗口表面的绘制结果，并不保证调用返回时已被用户看见 |
| GLSurfaceView.Renderer | 接收上下文创建、尺寸变化、逐帧绘制回调 |
| requestRender() / queueEvent() | 请求渲染，或将任务交给 GL 线程 |

updateTexImage() 要在持有相应 EGL/GL 上下文且该上下文为 current 的线程调用。帧可用回调不保证恰好在该线程，因此不要直接在任意回调线程执行 GL 更新。

AOSP GLSurfaceView 源码中，GL 线程调用 Renderer.onDrawFrame() 后会执行 EGL 的交换/提交操作，所以应用不一定能在自己的绘制方法里看到 eglSwapBuffers()。

若增加实时灰度滤镜，常见切入点是解码后的纹理采样和 Shader 处理；不需要为这个显示需求重新实现 MP4 解封装或 H.264 解码。

<span id="surfaceflinger-display" class="kb-anchor-offset"></span>

## 8. SurfaceFlinger 与 HWC：把各图层组织成屏幕内容

**小白版**

视频、弹幕、进度条和其他窗口需要一个总装过程，决定位置、遮挡、透明度以及什么时候更新屏幕。

**专业版**

SurfaceFlinger 是系统合成服务。它结合图层及其位置、裁剪、透明度、层级等信息，与 Hardware Composer（HWC）协调：

- 由硬件支持的图层直接交给显示合成硬件处理。
- 对需要的内容采用 GPU 客户端合成。
- 混合两种方式完成最终输出。

因此不能认为所有视频都必须先经应用 GL 绘制，再由系统 GPU 重画一次。是否需要应用后处理和 GPU 合成由路径、图层与硬件能力决定。

VSYNC 提供显示刷新节奏的同步参考。系统会提前调度工作，不是到刷新瞬间才从零开始解码和绘制。最终通过显示控制器、显示接口和面板控制变成像素的光；Android 盒子使用 HDMI 时，发光发生在电视面板端。

解码完成、提交缓冲区、合成完成、实际呈现是不同阶段。普通业务代码不直接调用 SurfaceFlinger 的内部合成接口。

<span id="audio-pcm-output" class="kb-anchor-offset"></span>

## 9. 音频：AAC 解码成 PCM 后，如何变成声音

**小白版**

声音也要先还原，然后排队让硬件稳定消费。“已经交给播放器”不等于“已经从扬声器响出来”。

**专业版**

普通 PCM 路径为：

```text
AAC → 音频解码 → PCM → AudioTrack
    → 系统音频服务（如 AudioFlinger 相关路径）→ HAL / 驱动
    → 音频硬件 → 扬声器
```

PCM 是按时间采样的数值序列。48kHz、双声道、16bit 的数据量为：

```text
48000 × 2 × 2 = 192000 字节 / 秒
```

一个 PCM 音频帧通常包含同一采样时刻各声道的采样值，不是一整张视频图像。

| AudioTrack API | 作用 |
| --- | --- |
| getMinBufferSize() | 获取相应配置的最低缓冲需求；实际稳定播放可能需要更大缓冲 |
| write() | 向播放缓冲写入数据，返回已接受的数据量，调用者需处理部分写入等情况 |
| play() / pause() | 开始与暂停播放 |
| getPlaybackHeadPosition() | 获取以音频帧计的播放头位置，需考虑计数回绕和重置 |
| getTimestamp() | 取得帧位置和时间的关联，API 19+，不是任意时刻都可用 |
| flush() | 在适用状态下清除未播放数据 |
| release() | 释放资源 |

write() 成功不表示声音已经播放完。播放器需考虑输出缓冲、硬件时钟和延迟。某些 TV 路径还会使用压缩音频直通、offload 或 tunneling，不能套用“所有音频必先在应用路径变成 PCM”的结论。

音频焦点由 AudioManager、AudioAttributes、AudioFocusRequest 等管理，协调应用之间的音频行为。它既不是音频解码器，也不是 TV 遥控器的 UI 焦点。

<span id="pts-av-synchronization" class="kb-anchor-offset"></span>

## 10. PTS 与音画同步：解码快，不应该播放快

**小白版**

30fps 的视频即使每秒能解码 100 帧，也应该按原本节奏播放。每帧有“该在第几秒出现”的时间表，不能刚算完就立刻显示。

**专业版**

PTS 是呈现时间戳，属于媒体时间；单调时钟是设备持续递增的计时基准。PTS 为 10 秒表示媒体中的某个位置，不是当前系统时间。

理想化映射如下：

```text
目标系统时间
= 起播系统时间
+ (当前帧 PTS - 起播媒体时间) / 播放速度
```

该公式解释两个时间域的映射，真实实现还需处理暂停、seek、输出延迟、时钟漂移、倍速与刷新节奏。

典型调度决策：

| 情况 | 处理方向 |
| --- | --- |
| 帧来早了 | 等待或安排未来呈现 |
| 时间合适 | 提交显示 |
| 已严重迟到 | 可能丢弃已解码的过时画面 |
| 整体落后过多 | 可能跳转到合适同步点重新追赶 |

丢弃解码后的输出，不等于任意跳过压缩输入。后续帧可能引用被跳过的内容。

常见普通音视频播放使用音频播放进度作为重要时钟来源。查阅的 Media3 实现中，MediaCodecAudioRenderer 通过 AudioSink 获取进度；DefaultMediaClock 使用可用的渲染器时钟并在需要时回退到独立时钟。

API 21 起，MediaCodec 有：

```kotlin
decoder.releaseOutputBuffer(outputIndex, renderTimestampNs)
```

对于 SurfaceView，这可以提供目标呈现时间，单位纳秒，需与 System.nanoTime() 对应的单调时间基准匹配。不能只把媒体 PTS 乘 1000 就当作正确的系统呈现时间。时间戳的含义与目标 Surface 有关，自定义 SurfaceTexture/GL 路径仍需要正确调度纹理消费和绘制提交。

音频写入位置、音频播放位置、视频解码位置和屏幕呈现位置可能不同；同步需要统一它们的时间关系。

<span id="playback-lifecycle-and-threads" class="kb-anchor-offset"></span>

## 11. 暂停、seek、播放结束与资源生命周期

**小白版**

播放器同时管理“读到哪里、算到哪里、响到哪里、显示到哪里”。暂停或拖动时，必须协调这些状态，不能只改变一个进度数字。

**专业版**

**暂停：**协调时钟与音视频输出。是否继续下载或少量预解码取决于策略；屏幕可保留最后一帧，不需要必然清空 Surface。

**Seek：**

```text
定位到目标附近的合适同步点
    ↓ 使旧数据、旧任务与旧输出失效
按需要清理解码、音频和调度状态
    ↓ 从可解码的位置继续
跳过目标之前不应呈现的内容
    ↓ 重新建立播放时钟关系
恢复输出
```

seekTo() 不保证直接返回任意目标时间对应的最终图像。普通 I 帧也不总是安全随机访问点，应服从码流格式、依赖和同步点定义。

**结束：**输入耗尽后向解码器提交 BUFFER_FLAG_END_OF_STREAM，仍需继续排出剩余输出，再处理音频尚未播完的缓冲。输入结束不等于输出结束。

**Surface 销毁：**先协调生产者停止使用旧目标，再按所有权解绑、释放或重建。框架管理的 SurfaceView 资源、应用创建的 Surface 包装对象、应用创建或接管的 SurfaceTexture，生命周期责任不同。isValid() 只是当时的检查，无法防止后续异步任务使用已失效对象。

**线程与执行主体：**

| 主体 | 常见职责 |
| --- | --- |
| UI 主线程 | 页面、控制交互、部分生命周期回调 |
| 播放器控制线程 | 状态机、命令、时间调度 |
| I/O 线程 | 文件、网络、缓存 |
| 解码线程 / 服务 / 硬件 | 压缩数据处理与输出 |
| GL 线程 | 纹理更新、GL 绘制 |
| 系统合成与显示 | 图层合成和呈现 |
| 系统音频线程与硬件 | 音频消费与输出 |

这是职责模型，不要求每行恰好对应一个固定线程或进程。旧任务可能在退出页面后才返回，因此需要处理状态、所有权及过期回调。

<span id="andruid-ott-player-source-map" class="kb-anchor-offset"></span>

## 12. andruid-ott 源码对照：在哪些位置能看到这些概念

以下路径相对于 andruid-ott 仓库根目录，来自 2026-10-26 已查阅的源码。路径是源码定位信息，不是本站文档路由；行号可能随提交变化。

| 文件 | 关键位置与已确认职责 |
| --- | --- |
| common/player/playercore-api/src/main/java/tv/danmaku/videoplayer/core/api/IMediaPlayControlContext.kt | resume、pause、seekTo、进度、音量与播放回调的统一控制接口 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/DefaultVideoRenderLayerFactory.kt | TYPE_LAYER_MAPPER 与 create：按配置等条件选择 SurfaceView、TextureView、GLSurfaceView 等 |
| common/player/playercore/src/main/java/tv/danmaku/videoplayer/coreV2/adapter/ijk/IjkMediaPlayAdapter.kt | 创建 IjkMediaPlayer；setVideoDisPlay 使用 setDisplay(holder) 或 setSurface(surface)，并处理解绑 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/SurfaceVideoRenderLayer.kt | surfaceChanged 中按条件绑定；surfaceDestroyed 中传入空目标 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/TextureVideoRenderLayer.kt | onSurfaceTextureAvailable 中构造 Surface(surfaceTexture) 并传给播放器 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/GLSurfaceVideoRenderLayer.kt | 创建 SurfaceTexture、Surface；收到新帧后请求绘制，在 onDrawFrame 更新纹理 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/VideoGLRender.kt | 绘制流程，可根据配置涉及 FBO 等中间处理 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/render/shader/BaseVideoShader.kt | samplerExternalOES、纹理变换、glDrawArrays |
| common/player/playercore/src/main/java/tv/danmaku/videoplayer/core/media/ijk/MediaCodecSelector.java | 根据 MIME 类型选择和保存解码器名称 |
| common/player/playercore/src/main/java/tv/danmaku/videoplayer/core/media/ijk/IjkOptionsHelper.java | 委托 IjkCodecHelper，结合系统版本与屏蔽规则查询解码器 |
| common/player/playercore/src/main/java/tv/danmaku/videoplayer/coreV2/audiomanager/PlayerAudioManager.kt | 按系统版本申请、释放音频焦点 |
| common/player/biliplayerimpl/src/main/java/tv/danmaku/biliplayerimpl/core/DefaultAudioFocusProcessor.kt | 将音频焦点变化与暂停、恢复行为连接 |

项目 GL 路径可以这样阅读：

```text
GLSurfaceVideoRenderLayer
    → 创建视频纹理、SurfaceTexture、Surface A
    → 通过 IMediaPlayRenderContext 交给播放器
    → 播放器提交图像
    → onFrameAvailable 请求绘制
    → onDrawFrame 更新纹理与变换
    → VideoGLRender / BaseVideoShader 绘制
    → GLSurfaceView 管理 EGL，提交 Surface B 的结果
```

必须保留三个边界：

1. 有 GL 实现不代表每次播放都会走 GL；具体取决于实际实例、配置和设备。
2. IJK 的内部可能使用原生代码与不同平台接入；本文用 MediaExtractor → MediaCodec 说明通用职责，不能据此认定项目 IJK 逐个调用了这些 Java API。
3. 源码中存在能力检测、硬解选项或焦点处理，不等于已验证某台设备的实际行为。

<span id="android-media-api-map" class="kb-anchor-offset"></span>

## 13. 常用 API 全景与 API 17 兼容边界

### 13.1 按职责记 API

| 类别 | API / 库 | 作用 |
| --- | --- | --- |
| 完整播放 | MediaPlayer、Media3 ExoPlayer | 封装播放流程、状态与控制 |
| 项目播放器 | IJK | 播放器库，不是 Android 系统 API |
| 解封装 | MediaExtractor、Media3 Extractor | 解析容器、轨道和压缩样本；是不同实现 |
| 编解码 | MediaCodec | 访问平台编解码组件 |
| 参数与能力 | MediaFormat、MediaCodecList、MediaCodecInfo | 描述格式，查询并选择实现 |
| 图像输出 | Surface、SurfaceHolder | 输出通道及 SurfaceView 管理接口 |
| 显示承载 | SurfaceView、TextureView | 不同显示、合成路径 |
| 图像加工 | SurfaceTexture、GLSurfaceView、OpenGL ES、EGL | 外部纹理接入、GPU 绘制与窗口提交 |
| 音频播放 | AudioTrack | 常见用法为流式 PCM 输出；也存在特殊编码输出模式 |
| 音频管理 | AudioManager、AudioAttributes、AudioFocusRequest | 音频用途、音量及焦点管理 |
| 系统控制 | MediaSession / Media3 MediaSession | 暴露媒体状态，接收系统媒体控制 |
| 音频采集 | AudioRecord | 采集 PCM 等输入数据 |
| 相机与屏幕采集 | Camera2、CameraX、MediaProjection | 相机图像、录屏或共享屏幕 |
| 简化录制 | MediaRecorder | 封装录制、编码、写文件 |
| 文件封装 | MediaMuxer | 将编码样本写入容器，不负责压缩编码 |
| 保护内容 | MediaDrm、MediaCrypto | 授权/密钥会话与解密播放接入 |
| 原生桥接 | JNI | Java/Kotlin 与原生代码连接，不是媒体播放器 |

播放一个已有 MP4，不要求同时使用 AudioRecord、Camera2、MediaProjection 或 MediaMuxer；它们主要属于采集、录制、处理和导出场景。

### 13.2 版本边界

2026-10-26 查阅的 andruid-ott dependencies.gradle 中，minSdkVersion 为 17。类存在不代表该类所有新方法都能在 API 17 裸调。

| 接口 | 最早 API level |
| --- | ---: |
| MediaCodec、MediaExtractor | 16 |
| MediaCodec.getInputBuffers() | 16，API 21 起弃用，但老设备仍需对应接口 |
| MediaMuxer | 18 |
| AudioTrack.getTimestamp() | 19 |
| MediaCodec.getInputBuffer() | 21 |
| MediaCodec.setCallback(callback) | 21 |
| MediaCodec.releaseOutputBuffer(index, timestampNs) | 21 |
| MediaCodec.setOutputSurface() | 23 |
| MediaCodec.setCallback(callback, handler) | 23 |
| AudioFocusRequest | 26 |

不同版本还存在行为差异。本文代码片段用于解释调用关系，不是可直接用于 API 17 的完整示例。采用新库时也必须检查该版本自身的 minSdk，不能因底层 API 历史悠久就认定新库支持旧电视。

<span id="video-misconceptions-and-troubleshooting" class="kb-anchor-offset"></span>

## 14. 常见误区与排查入口

| 误区 | 正确边界 |
| --- | --- |
| MP4 就是一种视频编码 | MP4 是容器，可承载不同音视频编码 |
| MediaExtractor 会输出图像 | 它主要提取压缩样本与轨道信息 |
| MediaCodec 一定硬解 | 它访问平台编解码器，所选实现和能力需确认 |
| 硬解就是 GPU 解码 | 专用媒体解码单元与 GPU 图形渲染职责不同 |
| Surface 就是一张图片 | 它是生产者输出入口，图像在图形缓冲区中 |
| SurfaceHolder 存第二份视频 | 它管理 SurfaceView 对应的 Surface 及生命周期 |
| BufferQueue 不复制，所以全链路零拷贝 | 后续处理仍可能读写或产生其他缓冲区 |
| onFrameAvailable 就是已经上屏 | 它只表示有可用图像 |
| AudioTrack.write 返回就是已经听到 | 数据可能仍在等待硬件消费 |
| 解码一帧就马上显示一帧 | 应按 PTS 和播放时钟调度 |
| SurfaceView 永远不能变换 | 能力和同步行为与系统版本及方案有关 |
| 调了 releaseOutputBuffer 就销毁解码器 | 它归还/提交一份输出，解码器生命周期另管 |
| 任意 I 帧都能安全 seek 起播 | 随机访问需要符合码流依赖和同步条件 |

| 现象 | 优先提出的问题 |
| --- | --- |
| 有声音但黑屏 | 视频解码成功了吗？Surface 是否有效并绑定？纹理是否更新？图层是否可见？ |
| 首帧慢 | 数据源、解封装、初始化、首个可解码点、Surface 准备、呈现分别耗时多少？ |
| 画面异常快 | 是否忽略 PTS，拿到输出就连续提交？ |
| 播放一段后卡住 | 是否未归还 codec 输出？消费者是否停了？图形队列是否背压？ |
| 嘴型对不上 | 时钟映射、音频输出延迟、seek 后基准是否正确？ |
| 页面返回后黑屏 | Surface 是否重建？播放器是否仍连接旧目标？ |
| 发热、掉帧 | 解码能力、额外图像转换、应用 GL、系统合成和内存带宽分别是什么情况？ |

这些是定位方向，不是仅凭现象就能下的故障结论。需要结合实际设备日志、轨迹和状态验证。

<span id="video-understanding-checks" class="kb-anchor-offset"></span>

## 15. 三个应用题与参考答案

**问题一：视频解码完成，但 SurfaceTexture 中的图像还未被 GL 消费，能说已显示了吗？**

不能。自定义 GL 路径还需要在正确上下文中更新纹理、绘制、提交窗口缓冲区，再由系统调度合成与显示。即使提交成功，也不等于用户已看到。

**问题二：播放进度是第 10 秒，但已解出第 11 秒的图像，应该立即显示吗？**

通常不应该。应根据该帧 PTS 与主播放时钟计算呈现时间；提前解码是准备数据，不是改变播放速度。

**问题三：给视频加实时灰度滤镜，通常在哪里实现？**

在解码后的图像处理阶段，例如 SurfaceTexture 外部纹理的 Shader 采样处理，再绘制到输出 Surface。通常无需重新实现容器解析或视频解码。受保护内容能否走相应 GPU 路径，还取决于安全上下文、驱动和设备能力。

建议学习顺序：先理解播放器状态和回调，再理解 Surface 生命周期，再理解编解码与图形缓冲区，随后学习 PTS/音画同步，最后深入 OpenGL、性能与设备兼容。

<span id="video-official-sources" class="kb-anchor-offset"></span>

## 16. 官方资料与源码入口

以下资料在 2026-10-26 的对话研究中查阅，用于支持上文机制说明。旧 AOSP SurfaceView 页面曾失效，Surface 类型差异采用现行 Media3 文档补充。

1. [MediaExtractor API](https://developer.android.com/reference/android/media/MediaExtractor)：轨道、样本、时间戳、seek。
2. [MediaCodec API](https://developer.android.com/reference/android/media/MediaCodec)：输入输出缓冲区、Surface 输出、EOS、版本与状态。
3. [AudioTrack API](https://developer.android.com/reference/android/media/AudioTrack)：PCM 输出、播放头与时间戳。
4. [AOSP Surface 和 SurfaceHolder](https://source.android.com/docs/core/graphics/arch-sh)：输出接口和 Holder。
5. [AOSP BufferQueue 和 Gralloc](https://source.android.com/docs/core/graphics/arch-bq-gralloc)：生产消费、句柄、分配与同步。
6. [AOSP SurfaceTexture](https://source.android.com/docs/core/graphics/arch-st)：外部纹理、图像更新、时间戳与变换。
7. [AOSP SurfaceFlinger 和 WindowManager](https://source.android.com/docs/core/graphics/surfaceflinger-windowmanager)：图层、合成与显示。
8. [AOSP 音频架构](https://source.android.com/docs/core/audio)：框架、JNI、服务、HAL 与驱动。
9. [Media3 Surface 类型选择](https://developer.android.com/media/media3/ui/surface)：SurfaceView/TextureView 的适用边界与版本差异。
10. [Media3 术语表](https://developer.android.com/media/media3/exoplayer/glossary)：轨道、容器、DataSource、Extractor、Renderer、直通与 tunneling。
11. [AOSP Surface.java](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/view/Surface.java) 与 [Surface JNI](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/jni/android_view_Surface.cpp)：消费者与生产者接口如何连接。
12. [AOSP SurfaceTexture.java](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/graphics/java/android/graphics/SurfaceTexture.java)：updateTexImage 的上下文要求。
13. [AOSP GLSurfaceView.java](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/opengl/java/android/opengl/GLSurfaceView.java)：GL 线程、onDrawFrame 和 EGL 提交。
14. [Media3 DefaultMediaClock](https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/DefaultMediaClock.java)：渲染器时钟与回退时钟。
15. [Media3 MediaCodecAudioRenderer](https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/audio/MediaCodecAudioRenderer.java)：音频进度与媒体时钟。
16. [Media3 MediaCodecVideoRenderer](https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/video/MediaCodecVideoRenderer.java)：输出丢弃与按目标时间提交。

若需要了解采集、处理、渲染与传输的整体成长路线，可结合 [从开发小白到音视频专家](/audio-video/from-beginner-to-audio-video-expert#audio-video-learning-roadmap) 阅读；其中历史平台和库清单需结合现行版本理解。

## 适合检索的问题

- Android 上一个 MP4 从文件字节到屏幕画面的完整过程是什么？
- Surface、SurfaceHolder、SurfaceView、SurfaceTexture、TextureView 和 GLSurfaceView 有什么区别？
- BufferQueue 为什么传递句柄？Fence 在音视频图形通路中解决什么问题？
- MediaExtractor、MediaCodec、MediaFormat、AudioTrack 分别处理什么数据？
- 为什么 onFrameAvailable、解码完成和真正上屏不是同一个时刻？
- PTS 为什么不能直接当成 System.nanoTime？音画同步为什么常参考音频播放进度？
- andruid-ott 的 IJK 与三种视频渲染路径分别在哪里？
- API 17 电视能否直接调用现代 MediaCodec API？
