# 你好，我是余宣均 👋

澳门大学 · [BubbleLab](https://www.bubbleapp.cn)

我长期做创作工具和 Agent 交互界面，覆盖 3D 细节修复、Blender 工作流和桌面端 Agent 控制。我与 AI 智能体深度协作，共同推进软件项目的设计、编码与迭代。

[English](README.md) · [个人网站](https://www.bubbleapp.cn) · [全部仓库](https://github.com/nanhudev?tab=repositories)

## [RefBake](https://github.com/nanhudev/refbake)

单图生成的 3D 网格常会丢掉罗盘上的刻度数字，直接投影又容易弄脏照片里看不到的背面。RefBake 可以只输入单张物体照片（搭配可选的 TripoSR 初始网格），也可以传入你自己的静态 GLB 和参考照片，通过算法相机对齐、有界轮廓校正和遮挡感知的细节迁移，输出带纹理的 GLB 模型。

[![RefBake 3D 擦除对比预览](./assets/reveal.webp)](https://nanhudev.github.io/refbake/)

**[在线 3D 对比预览](https://nanhudev.github.io/refbake/)** · **[项目源码](https://github.com/nanhudev/refbake)**

静态展示页公开收录了真实博物馆藏品，支持交互式 3D 擦除对比与背面检查。处理自己的图片或 GLB 模型时，请在本地运行。

## [StanceIK](https://github.com/nanhudev/stanceik)

[![StanceIK 预览图，左侧为带动画的风格化机器人，右侧嵌入 O3DE 实机片段，底部为足部接触时间线](./assets/stance.webp)](https://nanhudev.github.io/stanceik/?lang=zh)

StanceIK 是一套开源解析式动作提取工具，支持从游戏实机录像、单机位视频或同步双机画面中重建角色三维动作，并可选配 MediaPipe 作为前置关键点提取模块。它可导出适用于 Godot 等引擎流程的驱动骨骼 GLB 与稀疏旋转关键帧，同时提供逐帧的脚部接地、滑步与时序检视能力。

[在线画廊](https://nanhudev.github.io/stanceik/?lang=zh) · [StanceIK Godot 网页试玩场地](https://nanhudev.github.io/stanceik/play/?clip=06&actor=scout&lang=zh) · [v0.2.0 发布包](https://github.com/nanhudev/stanceik/releases/tag/v0.2.0)

[Benjamin Jillich / Open 3D Engine](https://docs.o3de.org/blog/posts/blog-motionmatching/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [StanceIK](https://github.com/nanhudev/stanceik/blob/main/docs/gameplay.zh-CN.md)

## 已发布的桌面工具

| 项目 | 用来做什么 | 下载 |
| --- | --- | --- |
| [DockBot](https://github.com/nanhudev/dockbot) | Windows 玻璃 Dock，内置 17 KB 本地意图模型，支持工作空间、应用控制和桌面整理。 | [Windows 下载](https://github.com/nanhudev/dockbot/releases) |
| [Chat2Blend](https://github.com/nanhudev/chat2blend) | 用可见的 AI 协作流程创建与调整 Blender 资产。 | [桌面版下载](https://github.com/nanhudev/chat2blend/releases) |
| [Agent2LLM](https://github.com/nanhudev/agent2llm) | 把持续的 AI 对话连接到编程 Agent，跟踪任务与执行结果。 | [桌面版下载](https://github.com/nanhudev/agent2llm/releases) |
| [HTML Video Workflow](https://github.com/nanhudev/html-video-workflow) | 输入主题，使用本地渲染与语音合成，生成含旁白和字幕的 MP4。 | [Windows 下载](https://github.com/nanhudev/html-video-workflow/releases) |
| [AI Teacher Coach](https://github.com/nanhudev/ai-teacher-coach) | AI 备课、原文复核与可编辑教学幻灯片。 | [桌面版下载](https://github.com/nanhudev/ai-teacher-coach/releases) |

[![DockBot 桌面预览](https://raw.githubusercontent.com/nanhudev/dockbot/main/docs/media/overview.png)](https://github.com/nanhudev/dockbot)

## 实验项目

[Botie](https://github.com/nanhudev/botie) — 语音驱动 3D 创作 ·
[AgentPet](https://github.com/nanhudev/AgentPet) — 编程 Agent 桌面伙伴 ·
[Local Voice Companion](https://github.com/nanhudev/local-voice-companion) — 本地语音与对话运行时 ·
[SEKAI](https://github.com/nanhudev/SEKAI) — 第一人称 RPG 原型

## 研究

[负数 Collatz 边界](https://github.com/nanhudev/negative-collatz-boundary-1e10) — OpenCL 穷举、论文与复现数据 ·
[TradeScope AI](https://github.com/nanhudev/tradescope-ai) — 市场数据与分析工具 ·
[Quant Research Lab](https://github.com/nanhudev/quant-research-lab) — 回测与样本外实验
