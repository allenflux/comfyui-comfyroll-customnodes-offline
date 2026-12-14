# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)　·　[下一页](ports-12.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [📝 CR Encode Scheduled Prompts](#node-101) | `CR Encode Scheduled Prompts` | 4 / 0 | `CONDITIONING` · `STRING` |
| [📝 CR Keyframe List](#node-102) | `CR Keyframe List` | 2 / 0 | `STRING` |
| [🔢 CR Gradient Float](#node-103) | `CR Gradient Float` | 6 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Gradient Integer](#node-104) | `CR Gradient Integer` | 6 / 0 | `INT` · `STRING` |
| [🔢 CR Increment Float](#node-105) | `CR Increment Float` | 5 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Increment Integer](#node-106) | `CR Increment Integer` | 5 / 0 | `INT` · `STRING` |
| [🔢 CR Interpolate Latents](#node-107) | `CR Interpolate Latents` | 4 / 0 | `LATENT` · `STRING` |
| [🛠️ CR Current Frame](#node-108) | `CR Current Frame` | 2 / 0 | `INT` |
| [🛠️ CR Debatch Frames](#node-109) | `CR Debatch Frames` | 1 / 0 | `IMAGE` |
| [🌁 CR Color Panel](#node-110) | `CR Color Panel` | 3 / 1 | `IMAGE` · `STRING` |

<a name="node-101"></a>

### 📝 CR Encode Scheduled Prompts

工作流标识 `CR Encode Scheduled Prompts`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

```mermaid
flowchart LR
    N["CR Encode Scheduled Prompts"]
    A["clip · CLIP<br/>current_prompt · STRING<br/>next_prompt · STRING<br/>weight · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `current_prompt` | `STRING` | 文本 |
| 必填 | `next_prompt` | `STRING` | 文本 |
| 必填 | `weight` | `FLOAT` | -9999.0 ～ 9999.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-102"></a>

### 📝 CR Keyframe List

工作流标识 `CR Keyframe List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

```mermaid
flowchart LR
    N["CR Keyframe List"]
    A["keyframe_list · STRING<br/>keyframe_format · COMBO"] -->|必填| N
    N -->|输出| Z["keyframe_list · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keyframe_list` | `STRING` | 文本 |
| 必填 | `keyframe_format` | `COMBO` | 下拉选项 |
| 输出 1 | `keyframe_list` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-103"></a>

### 🔢 CR Gradient Float

工作流标识 `CR Gradient Float`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

```mermaid
flowchart LR
    N["CR Gradient Float"]
    A["start_value · FLOAT<br/>end_value · FLOAT<br/>start_frame · INT<br/>frame_duration · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `end_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `gradient_profile` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-104"></a>

### 🔢 CR Gradient Integer

工作流标识 `CR Gradient Integer`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

```mermaid
flowchart LR
    N["CR Gradient Integer"]
    A["start_value · INT<br/>end_value · INT<br/>start_frame · INT<br/>frame_duration · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `end_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `gradient_profile` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-105"></a>

### 🔢 CR Increment Float

工作流标识 `CR Increment Float`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

```mermaid
flowchart LR
    N["CR Increment Float"]
    A["start_value · FLOAT<br/>step · FLOAT<br/>start_frame · INT<br/>frame_duration · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `step` | `FLOAT` | -9999.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-106"></a>

### 🔢 CR Increment Integer

工作流标识 `CR Increment Integer`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

```mermaid
flowchart LR
    N["CR Increment Integer"]
    A["start_value · INT<br/>step · INT<br/>start_frame · INT<br/>frame_duration · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `step` | `INT` | -9999.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-107"></a>

### 🔢 CR Interpolate Latents

工作流标识 `CR Interpolate Latents`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

```mermaid
flowchart LR
    N["CR Interpolate Latents"]
    A["latent1 · LATENT<br/>latent2 · LATENT<br/>weight · FLOAT<br/>method · COMBO"] -->|必填| N
    N -->|输出| Z["LATENT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent1` | `LATENT` | 潜空间样本 |
| 必填 | `latent2` | `LATENT` | 潜空间样本 |
| 必填 | `weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `method` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-108"></a>

### 🛠️ CR Current Frame

工作流标识 `CR Current Frame`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Current Frame"]
    A["index · INT<br/>print_to_console · COMBO"] -->|必填| N
    N -->|输出| Z["index · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | -10000 ～ 10000 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 输出 1 | `index` | `INT` | 整数 |

<a name="node-109"></a>

### 🛠️ CR Debatch Frames

工作流标识 `CR Debatch Frames`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Debatch Frames"]
    A["frames · IMAGE"] -->|必填| N
    N -->|输出| Z["debatched_frames · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `frames` | `IMAGE` | 图像批次 |
| 输出 1 | `debatched_frames` | `IMAGE` | 列表 |

<a name="node-110"></a>

### 🌁 CR Color Panel

工作流标识 `CR Color Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

```mermaid
flowchart LR
    N["CR Color Panel"]
    A["panel_width · INT<br/>panel_height · INT<br/>fill_color · COMBO"] -->|必填| N
    B["fill_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `panel_width` | `INT` | 8 ～ 4096 |
| 必填 | `panel_height` | `INT` | 8 ～ 4096 |
| 必填 | `fill_color` | `COMBO` | 下拉选项 |
| 可选 | `fill_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)　·　[下一页](ports-12.md)
