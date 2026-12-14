# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🚌 CR 8 Channel Out](#node-11) | `CR 8 Channel Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🚌 CR Data Bus In](#node-12) | `CR Data Bus In` | 0 / 5 | `PIPE_LINE` · `STRING` |
| [🚌 CR Data Bus Out](#node-13) | `CR Data Bus Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🛩 CR Image Pipe In](#node-14) | `CR Image Pipe In` | 0 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Edit](#node-15) | `CR Image Pipe Edit` | 1 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Out](#node-16) | `CR Image Pipe Out` | 1 / 0 | `PIPE_LINE` · `IMAGE` · `INT` … |
| [CR Aspect Ratio SDXL (Legacy)](#node-17) | `CR Aspect Ratio SDXL` | 7 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR Image Size (Legacy)](#node-18) | `CR Image Size` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR SDXL Prompt Mixer (Legacy)](#node-19) | `CR SDXL Prompt Mixer` | 0 / 5 | `STRING` |
| [CR Seed to Int (Legacy)](#node-20) | `CR Seed to Int` | 1 / 0 | `INT` · `STRING` |

<a name="node-11"></a>

### 🚌 CR 8 Channel Out

工作流标识 `CR 8 Channel Out`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

```mermaid
flowchart LR
    N["CR 8 Channel Out"]
    A["pipe · PIPE_LINE"] -->|必填| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>ch1 · *<br/>ch2 · *<br/>ch3 · *<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `ch1` | `*` | 通配类型 |
| 输出 3 | `ch2` | `*` | 通配类型 |
| 输出 4 | `ch3` | `*` | 通配类型 |
| 输出 5 | `ch4` | `*` | 通配类型 |
| 输出 6 | `ch5` | `*` | 通配类型 |
| 输出 7 | `ch6` | `*` | 通配类型 |
| 输出 8 | `ch7` | `*` | 通配类型 |
| 输出 9 | `ch8` | `*` | 通配类型 |
| 输出 10 | `show_help` | `STRING` | 文本 |

<a name="node-12"></a>

### 🚌 CR Data Bus In

工作流标识 `CR Data Bus In`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

```mermaid
flowchart LR
    N["CR Data Bus In"]
    B["pipe · *<br/>any1 · *<br/>any2 · *<br/>any3 · *<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `pipe` | `*` | 通配类型 |
| 可选 | `any1` | `*` | 通配类型 |
| 可选 | `any2` | `*` | 通配类型 |
| 可选 | `any3` | `*` | 通配类型 |
| 可选 | `any4` | `*` | 通配类型 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-13"></a>

### 🚌 CR Data Bus Out

工作流标识 `CR Data Bus Out`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

```mermaid
flowchart LR
    N["CR Data Bus Out"]
    A["pipe · PIPE_LINE"] -->|必填| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>any1 · *<br/>any2 · *<br/>any3 · *<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `any1` | `*` | 通配类型 |
| 输出 3 | `any2` | `*` | 通配类型 |
| 输出 4 | `any3` | `*` | 通配类型 |
| 输出 5 | `any4` | `*` | 通配类型 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-14"></a>

### 🛩 CR Image Pipe In

工作流标识 `CR Image Pipe In`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

```mermaid
flowchart LR
    N["CR Image Pipe In"]
    B["image · IMAGE<br/>width · INT<br/>height · INT<br/>upscale_factor · FLOAT"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `width` | `INT` | 64 ～ 2048 |
| 可选 | `height` | `INT` | 64 ～ 2048 |
| 可选 | `upscale_factor` | `FLOAT` | 1 ～ 2000 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-15"></a>

### 🛩️ CR Image Pipe Edit

工作流标识 `CR Image Pipe Edit`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

```mermaid
flowchart LR
    N["CR Image Pipe Edit"]
    A["pipe · PIPE_LINE"] -->|必填| N
    B["image · IMAGE<br/>width · INT<br/>height · INT<br/>upscale_factor · FLOAT"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `width` | `INT` | 接线输入 |
| 可选 | `height` | `INT` | 接线输入 |
| 可选 | `upscale_factor` | `FLOAT` | 接线输入 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-16"></a>

### 🛩️ CR Image Pipe Out

工作流标识 `CR Image Pipe Out`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

```mermaid
flowchart LR
    N["CR Image Pipe Out"]
    A["pipe · PIPE_LINE"] -->|必填| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>image · IMAGE<br/>width · INT<br/>height · INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `image` | `IMAGE` | 图像批次 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |
| 输出 5 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-17"></a>

### CR Aspect Ratio SDXL (Legacy)

工作流标识 `CR Aspect Ratio SDXL`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

```mermaid
flowchart LR
    N["CR Aspect Ratio SDXL (Legacy)"]
    A["width · INT<br/>height · INT<br/>aspect_ratio · COMBO<br/>swap_dimensions · COMBO<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["INT<br/>INT<br/>FLOAT<br/>FLOAT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor1` | `FLOAT` | 1 ～ 2000 |
| 必填 | `upscale_factor2` | `FLOAT` | 1 ～ 2000 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `INT` | `INT` | 整数 |
| 输出 3 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 4 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 5 | `INT` | `INT` | 整数 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-18"></a>

### CR Image Size (Legacy)

工作流标识 `CR Image Size`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

```mermaid
flowchart LR
    N["CR Image Size (Legacy)"]
    A["width · INT<br/>height · INT<br/>upscale_factor · FLOAT"] -->|必填| N
    N -->|输出| Z["Width · INT<br/>Height · INT<br/>upscale_factor · FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `upscale_factor` | `FLOAT` | 1 ～ 2000 |
| 输出 1 | `Width` | `INT` | 整数 |
| 输出 2 | `Height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-19"></a>

### CR SDXL Prompt Mixer (Legacy)

工作流标识 `CR SDXL Prompt Mixer`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

```mermaid
flowchart LR
    N["CR SDXL Prompt Mixer (Legacy)"]
    B["prompt_positive · STRING<br/>prompt_negative · STRING<br/>style_positive · STRING<br/>style_negative · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["pos_g · STRING<br/>pos_l · STRING<br/>pos_r · STRING<br/>neg_g · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `prompt_positive` | `STRING` | 文本 |
| 可选 | `prompt_negative` | `STRING` | 文本 |
| 可选 | `style_positive` | `STRING` | 文本 |
| 可选 | `style_negative` | `STRING` | 文本 |
| 可选 | `preset` | `COMBO` | 下拉选项 |
| 输出 1 | `pos_g` | `STRING` | 文本 |
| 输出 2 | `pos_l` | `STRING` | 文本 |
| 输出 3 | `pos_r` | `STRING` | 文本 |
| 输出 4 | `neg_g` | `STRING` | 文本 |
| 输出 5 | `neg_l` | `STRING` | 文本 |
| 输出 6 | `neg_r` | `STRING` | 文本 |

<a name="node-20"></a>

### CR Seed to Int (Legacy)

工作流标识 `CR Seed to Int`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

```mermaid
flowchart LR
    N["CR Seed to Int (Legacy)"]
    A["seed · SEED"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `SEED` | — |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
