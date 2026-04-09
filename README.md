# docker-videoseal

一个面向部署的 `Gradio` 项目说明文档，目标是把 [facebookresearch/videoseal](https://github.com/facebookresearch/videoseal) 封装成可直接使用的 Web UI 和 Docker 镜像。

## 当前状态

截至 2026-04-09，本仓库目前只有说明文档：

- 已定义项目目标、实现范围和实施计划。
- 还没有开始编写应用代码、Dockerfile 或依赖清单。
- 本 README 描述的是计划实现的内容，不是当前已实现功能。

相关文档：

- [AGENTS.md](./AGENTS.md): 后续 agent / 开发者协作约束
- [PLAN.md](./PLAN.md): 分阶段实施计划

## 项目目标

本项目将实现一个基于 `Gradio` 的 `videoseal` Web UI，满足以下要求：

- 支持上游说明中的不同官方模型进行 watermark 添加与 watermark 检测。
- 支持图片和视频两类输入。
- 针对模型推理，允许按环境选择：
  - CPU 推理
  - CUDA 推理
- 当所选运行环境不支持某些模型时，UI 中不展示这些模型，避免用户选到不可运行组合。
- 当本地缺少模型时，允许从上游官方地址远程下载并缓存。
- 最终交付可用的 Docker 镜像，至少包含：
  - CPU-only 镜像
  - NVIDIA CUDA 镜像

## 上游信息基线

以下信息来自上游 `facebookresearch/videoseal` 仓库 README 和 model card，作为本项目的事实基线：

- 上游公开列出的官方模型包括：
  - `pixelseal`
  - `chunkyseal`
  - `videoseal`，其别名指向 `videoseal_1.0`
  - `videoseal_1.0`
  - `videoseal_0.0`
- 上游 README 明确展示了 `videoseal.load("videoseal")`、`videoseal.load("pixelseal")`、`videoseal.load("chunkyseal")` 的加载方式。
- 上游 `videoseal.load(...)` 会按 model card 解析 checkpoint，并在首次使用时自动下载。
- 上游 model card 当前指向的 checkpoint 来源包括：
  - `https://dl.fbaipublicfiles.com/videoseal/pixelseal/checkpoint.pth`
  - `https://dl.fbaipublicfiles.com/videoseal/chunkyseal/checkpoint.pth`
  - `https://dl.fbaipublicfiles.com/videoseal/y_256b_img.pth`
  - `https://huggingface.co/facebook/video_seal/checkpoint.pth`

这意味着本项目不需要重新定义一套脱离上游的模型格式；应优先复用上游 model card 和加载逻辑。

## 目标功能

第一阶段目标功能如下。

### 1. 图片 Watermark

- 上传单张图片
- 选择模型
- 输入待嵌入消息或选择自动生成消息
- 生成带 watermark 的图片
- 输出检测结果、bit 预测结果和必要的可视化信息

### 2. 图片 Detect

- 上传图片
- 选择模型
- 运行 watermark 检测
- 输出：
  - 是否检测到 watermark
  - 解码后的 bit / payload
  - 置信度或相近指标

### 3. 视频 Watermark

- 上传视频
- 选择模型
- 选择推理设备：`cpu` 或 `cuda`
- 生成带 watermark 的视频
- 保留音频时，尽量保持原音频流

### 4. 视频 Detect

- 上传视频
- 选择模型
- 选择推理设备
- 运行 watermark 检测
- 输出视频级检测结果和必要的逐帧/聚合信息

### 5. 模型管理

- 展示本地模型缓存状态
- 缺少模型时支持按需下载
- 可以手动触发下载，而不是只能在首次推理时被动触发
- 清楚展示模型来源、缓存位置和可用状态

### 6. 环境状态展示

- 当前 `torch` 设备能力
- 是否检测到 CUDA
- `ffmpeg` 可用性
- 当前模型缓存目录

## 运行支持情况

本项目只区分模型推理设备，不再把“视频编解码后端”作为单独的用户选项提供。

### 模型推理设备

- `cpu`
- `cuda`

这个能力影响 `videoseal` 模型本身是否能加载、推理速度是否可接受、显存或内存是否足够。

视频输入输出按普通视频文件处理，优先复用上游已经使用的 `torchvision` / `ffmpeg` 方式，不额外设计 `cpu` / `nvidia` 编解码后端切换。

## 模型展示策略

由于不同模型在 CPU 上的可运行性、内存占用和时延可能差异很大，本项目不会假设“上游能加载 = 本项目所有环境都可展示”。

实现上将采用“运行时探测 + 维护兼容矩阵”的策略：

- 每个模型维护最少以下属性：
  - `model_id`
  - `display_name`
  - `bits`
  - `supports_image_embed`
  - `supports_image_detect`
  - `supports_video_embed`
  - `supports_video_detect`
  - `supports_infer_cpu`
  - `supports_infer_cuda`
  - `download_urls`
  - `status`
- UI 根据当前环境和用户选择动态调整模型列表。
- 对于“仅 GPU 可接受”或“尚未通过 CPU 验证”的模型，在 CPU 模式下不展示。
- 不允许把不兼容模型显示出来后，等到执行时再给用户抛出低质量错误。

这里的“隐藏”是本项目的界面规则，不是对上游能力的武断推断。是否支持 CPU，以本项目实测和验证结果为准。

## 远程下载策略

模型下载的目标是“可控、可见、可缓存”，不是“默默联网”。

计划中的策略：

- 默认优先使用上游官方 model card 与 checkpoint URL。
- 下载目录可配置。
- 若本地不存在所需模型：
  - 可在推理前由用户手动触发下载
  - 也可在首次推理前自动触发下载
- UI 应明确展示：
  - 正在下载哪个模型
  - 文件保存到哪里
  - 下载成功或失败原因
- 需要为 Docker 场景预留持久化缓存目录，避免容器重建后重复下载大文件。

## Docker 镜像目标

本项目最终将打包为可直接运行的 Docker 镜像。

### 交付形式

计划至少提供两类镜像：

- `cpu`
  - 适用于无 GPU 环境
  - 支持 CPU 推理
- `cuda`
  - 适用于具备 NVIDIA GPU 的环境
  - 支持 CUDA 推理

### 设计原则

- 不把 CPU 和 CUDA 依赖硬塞进一个难维护的单镜像。
- 模型缓存目录做成 volume。
- 输入、输出、缓存目录都支持挂载。
- 运行时需要能清楚看到当前探测到的设备、`ffmpeg` 和模型缓存状态。

### 目标运行方式

以下命令是目标交付样式，不代表当前仓库已经可执行：

```bash
# CPU-only
docker run --rm -p 7860:7860 \
  -v $(pwd)/models:/app/models \
  -v $(pwd)/data:/app/data \
  <image>:cpu
```

```bash
# CUDA
docker run --rm --gpus all -p 7860:7860 \
  -v $(pwd)/models:/app/models \
  -v $(pwd)/data:/app/data \
  <image>:cuda
```

## 非目标

除非后续明确追加，否则以下内容不在第一阶段范围内：

- 训练、微调、蒸馏或评测流水线
- 第三方 baseline 全量集成
- Apple Silicon `mps` 首发支持
- 多用户权限系统
- 分布式部署或 Kubernetes 方案
- 与对象存储、消息队列、数据库的复杂集成

## 设计原则

- 复用上游 `videoseal` 官方模型和加载逻辑，不重复造模型装载层。
- 不额外设计 NVIDIA 视频编解码开关，先沿用上游视频读写路径。
- 对不可用模型做前置过滤，而不是事后报错。
- 对远程下载、设备探测、模型缓存和 Docker 挂载位置提供清楚的信息。
- 先保证单机部署可靠，再谈复杂扩展。

## 许可

本项目计划采用 `MIT License`。

你可以在遵守 `MIT License` 条件的前提下使用、复制、修改、发布和分发本项目。核心要求是保留版权声明和许可声明。

如果后续仓库加入正式的 [LICENSE](/Users/hushun/dev/docker-videoseal/LICENSE) 文件，应以该文件为准。

## 第三方许可声明

本项目基于并依赖上游 `facebookresearch/videoseal` 项目。

- 上游项目：`facebookresearch/videoseal`
- 上游仓库：`https://github.com/facebookresearch/videoseal`
- 上游许可证：`MIT License`

根据上游 `MIT License` 的要求，在使用、复制、修改或分发上游代码或其衍生内容时，必须保留原始版权声明和许可声明。

上游项目的版权声明如下：

```text
Copyright (c) Meta Platforms, Inc. and affiliates.
All rights reserved.
```

上游项目采用 `MIT License`。如果本项目后续直接包含、复制或修改了上游源码文件，应在对应文件、随附许可证文件或第三方声明文件中继续保留上游的版权和许可信息。

## 推荐实施顺序

1. 定义模型兼容矩阵和运行时能力探测。
2. 先完成图片 watermark / detect。
3. 再完成视频 watermark / detect。
4. 再补 Docker CPU 镜像。
5. 最后补 CUDA 镜像。

详细分解见 [PLAN.md](./PLAN.md)。
