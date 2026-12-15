# Comfyroll Custom Nodes

简体中文 · [English](README.en.md)

## 简介

为批量出图和动画制作提供画幅预设、模型与 LoRA 组合、分支开关及参数调度工具。

**主要功能**

- 提供 SDXL、横幅和社交媒体画幅预设
- 支持交换宽高、预缩放和批量潜变量输出
- 组合 LoRA、ControlNet 与多级放大模型

<details>
<summary>常用参数的可选值</summary>

- [🔳 CR Aspect Ratio](docs-cn/ports-06.md#node-60) · `aspect_ratio`  
  `custom` · `SD1.5 - 1:1 square 512x512` · `SD1.5 - 2:3 portrait 512x768` · `SD1.5 - 3:4 portrait 512x682` · `SD1.5 - 3:2 landscape 768x512` · `SD1.5 - 4:3 landscape 682x512` · `SD1.5 - 16:9 cinema 910x512` · `SD1.5 - 1.85:1 cinema 952x512` · `SD1.5 - 2:1 cinema 1024x512` · `SDXL - 1:1 square 1024x1024` · `SDXL - 3:4 portrait 896x1152` · `SDXL - 5:8 portrait 832x1216` · `SDXL - 9:16 portrait 768x1344` · `SDXL - 9:21 portrait 640x1536` · `SDXL - 4:3 landscape 1152x896` · `SDXL - 3:2 landscape 1216x832` · `SDXL - 16:9 landscape 1344x768` · `SDXL - 21:9 landscape 1536x640`

</details>

<a name="catalog"></a>

[查看全部 199 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按预设画幅创建潜变量批次</summary>

从画幅预设开始，按需要交换宽高并设置批量大小，再将空潜变量接入采样器。制作多组图像时，可让各分支共用这套尺寸设置。

相关节点　[🔳 CR Aspect Ratio](docs-cn/ports-06.md#node-60)

![按预设画幅创建潜变量批次](docs-cn/art/workflow.svg)

![🔳 CR Aspect Ratio 接线图](docs-cn/art/node-060.svg)

</details>

<details>
<summary>按颜色名称填充色板</summary>

将 `fill_color` 设为 `teal`，生成一块纯青绿色色板。

示例节点　[🌁 CR Color Panel](docs-cn/ports-11.md#node-110)

![按颜色名称填充色板](docs-cn/art/node-110.svg)

</details>

## ComfyUI 工作流

[按颜色名称填充色板 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/163-cr-color-panel.json)

预览图尺寸应为 `80 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-comfyroll-customnodes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🔳 CR Aspect Ratio`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-comfyroll-customnodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`29` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `2` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
