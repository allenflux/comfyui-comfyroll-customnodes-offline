# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [💊 CR Apply LoRA Stack](#node-21) | `CR Apply LoRA Stack` | 3 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR Load LoRA](#node-22) | `CR Load LoRA` | 6 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR LoRA Stack](#node-23) | `CR LoRA Stack` | 12 / 1 | `LORA_STACK` · `STRING` |
| [💊 CR Random LoRA Stack](#node-24) | `CR Random LoRA Stack` | 18 / 1 | `LORA_STACK` |
| [💊 CR Random Weight LoRA](#node-25) | `CR Random Weight LoRA` | 7 / 1 | `LORA_STACK` |
| [📉 CR XY From Folder](#node-26) | `CR XY From Folder` | 8 / 1 | `IMAGE` · `BOOLEAN` · `STRING` |
| [📉 CR XY Index](#node-27) | `CR XY Index` | 3 / 0 | `INT` · `STRING` |
| [📉 CR XY Interpolate](#node-28) | `CR XY Interpolate` | 10 / 0 | `FLOAT` · `STRING` · `BOOLEAN` |
| [📉 CR XY List](#node-29) | `CR XY List` | 9 / 0 | `STRING` · `BOOLEAN` |
| [📉 CR XY Save Grid Image](#node-30) | `CR XY Save Grid Image` | 5 / 2 | 执行终点 |

<a name="node-21"></a>

### 💊 CR Apply LoRA Stack

工作流标识 `CR Apply LoRA Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

```mermaid
flowchart LR
    N["CR Apply LoRA Stack"]
    A["model · MODEL<br/>clip · CLIP<br/>lora_stack · LORA_STACK"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-22"></a>

### 💊 CR Load LoRA

工作流标识 `CR Load LoRA`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

```mermaid
flowchart LR
    N["CR Load LoRA"]
    A["model · MODEL<br/>clip · CLIP<br/>switch · COMBO<br/>lora_name · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `switch` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-23"></a>

### 💊 CR LoRA Stack

工作流标识 `CR LoRA Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

```mermaid
flowchart LR
    N["CR LoRA Stack"]
    A["switch_1 · COMBO<br/>lora_name_1 · COMBO<br/>model_weight_1 · FLOAT<br/>clip_weight_1 · FLOAT<br/>另有 8 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `switch_1` | `COMBO` | 下拉选项 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `switch_2` | `COMBO` | 下拉选项 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `switch_3` | `COMBO` | 下拉选项 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-24"></a>

### 💊 CR Random LoRA Stack

工作流标识 `CR Random LoRA Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

```mermaid
flowchart LR
    N["CR Random LoRA Stack"]
    A["exclusive_mode · COMBO<br/>stride · INT<br/>force_randomize_after_stride · COMBO<br/>lora_name_1 · COMBO<br/>另有 14 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `exclusive_mode` | `COMBO` | 下拉选项 |
| 必填 | `stride` | `INT` | 1 ～ 1000 |
| 必填 | `force_randomize_after_stride` | `COMBO` | 下拉选项 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `switch_1` | `COMBO` | 下拉选项 |
| 必填 | `chance_1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `model_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `switch_2` | `COMBO` | 下拉选项 |
| 必填 | `chance_2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `model_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `switch_3` | `COMBO` | 下拉选项 |
| 必填 | `chance_3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `model_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-25"></a>

### 💊 CR Random Weight LoRA

工作流标识 `CR Random Weight LoRA`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

```mermaid
flowchart LR
    N["CR Random Weight LoRA"]
    A["stride · INT<br/>force_randomize_after_stride · COMBO<br/>lora_name · COMBO<br/>switch · COMBO<br/>另有 3 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `stride` | `INT` | 1 ～ 1000 |
| 必填 | `force_randomize_after_stride` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `switch` | `COMBO` | 下拉选项 |
| 必填 | `weight_min` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `weight_max` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-26"></a>

### 📉 CR XY From Folder

工作流标识 `CR XY From Folder`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

```mermaid
flowchart LR
    N["CR XY From Folder"]
    A["image_folder · COMBO<br/>start_index · INT<br/>end_index · INT<br/>max_columns · INT<br/>另有 4 项"] -->|必填| N
    B["trigger · BOOLEAN"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>trigger · BOOLEAN<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_folder` | `COMBO` | 下拉选项 |
| 必填 | `start_index` | `INT` | 0 ～ 10000 |
| 必填 | `end_index` | `INT` | 1 ～ 10000 |
| 必填 | `max_columns` | `INT` | 1 ～ 10000 |
| 必填 | `x_annotation` | `STRING` | 文本 |
| 必填 | `y_annotation` | `STRING` | 文本 |
| 必填 | `font_size` | `INT` | 整数 |
| 必填 | `gap` | `INT` | 整数 |
| 可选 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-27"></a>

### 📉 CR XY Index

工作流标识 `CR XY Index`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

```mermaid
flowchart LR
    N["CR XY Index"]
    A["x_columns · INT<br/>y_rows · INT<br/>index · INT"] -->|必填| N
    N -->|输出| Z["x · INT<br/>y · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x_columns` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `y_rows` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `index` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `x` | `INT` | 整数 |
| 输出 2 | `y` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-28"></a>

### 📉 CR XY Interpolate

工作流标识 `CR XY Interpolate`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

```mermaid
flowchart LR
    N["CR XY Interpolate"]
    A["x_columns · INT<br/>x_start_value · FLOAT<br/>x_step · FLOAT<br/>x_annotation_prepend · STRING<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["X · FLOAT<br/>Y · FLOAT<br/>x_annotation · STRING<br/>y_annotation · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x_columns` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `x_start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `x_step` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `x_annotation_prepend` | `STRING` | 文本 |
| 必填 | `y_rows` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `y_start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `y_step` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `y_annotation_prepend` | `STRING` | 文本 |
| 必填 | `index` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `gradient_profile` | `COMBO` | 下拉选项 |
| 输出 1 | `X` | `FLOAT` | 浮点数 |
| 输出 2 | `Y` | `FLOAT` | 浮点数 |
| 输出 3 | `x_annotation` | `STRING` | 文本 |
| 输出 4 | `y_annotation` | `STRING` | 文本 |
| 输出 5 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-29"></a>

### 📉 CR XY List

工作流标识 `CR XY List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

```mermaid
flowchart LR
    N["CR XY List"]
    A["index · INT<br/>list1 · STRING<br/>x_prepend · STRING<br/>x_append · STRING<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["X · STRING<br/>Y · STRING<br/>x_annotation · STRING<br/>y_annotation · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `list1` | `STRING` | 文本 |
| 必填 | `x_prepend` | `STRING` | 文本 |
| 必填 | `x_append` | `STRING` | 文本 |
| 必填 | `x_annotation_prepend` | `STRING` | 文本 |
| 必填 | `list2` | `STRING` | 文本 |
| 必填 | `y_prepend` | `STRING` | 文本 |
| 必填 | `y_append` | `STRING` | 文本 |
| 必填 | `y_annotation_prepend` | `STRING` | 文本 |
| 输出 1 | `X` | `STRING` | 文本 |
| 输出 2 | `Y` | `STRING` | 文本 |
| 输出 3 | `x_annotation` | `STRING` | 文本 |
| 输出 4 | `y_annotation` | `STRING` | 文本 |
| 输出 5 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-30"></a>

### 📉 CR XY Save Grid Image

工作流标识 `CR XY Save Grid Image`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

```mermaid
flowchart LR
    N["CR XY Save Grid Image"]
    A["mode · COMBO<br/>output_folder · COMBO<br/>image · IMAGE<br/>filename_prefix · STRING<br/>另有 1 项"] -->|必填| N
    B["output_path · STRING<br/>trigger · BOOLEAN"] -->|可选| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Save` / `Preview` |
| 必填 | `output_folder` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `file_format` | `COMBO` | 下拉选项 |
| 可选 | `output_path` | `STRING` | 文本 |
| 可选 | `trigger` | `BOOLEAN` | 布尔值 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
