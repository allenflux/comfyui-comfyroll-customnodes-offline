# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [⌨️ CR Load GIF As List](#node-41) | `CR Load GIF As List` | 4 / 1 | `IMAGE` · `MASK` · `STRING` |
| [⌨️ CR Load Image List](#node-42) | `CR Load Image List` | 3 / 1 | `IMAGE` · `STRING` |
| [⌨️ CR Load Image List Plus](#node-43) | `CR Load Image List Plus` | 3 / 1 | `IMAGE` · `MASK` · `INT` … |
| [🛠️ CR Batch Images From List](#node-44) | `CR Batch Images From List` | 1 / 0 | `IMAGE` · `STRING` |
| [🛠️ CR Intertwine Lists](#node-45) | `CR Intertwine Lists` | 2 / 0 | `STRING` |
| [🛠️ CR Repeater](#node-46) | `CR Repeater` | 2 / 0 | `*` · `STRING` |
| [🛠️ CR Text List To String](#node-47) | `CR Text List To String` | 1 / 0 | `STRING` |
| [🛠️ CR XY Product](#node-48) | `CR XY Product` | 2 / 0 | `*` · `STRING` |
| [⚙️ CR Combine Prompt](#node-49) | `CR Combine Prompt` | 0 / 5 | `STRING` |
| [⚙️ CR Conditioning Mixer](#node-50) | `CR Conditioning Mixer` | 4 / 0 | `CONDITIONING` · `STRING` |

<a name="node-41"></a>

### ⌨️ CR Load GIF As List

工作流标识 `CR Load GIF As List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

```mermaid
flowchart LR
    N["CR Load GIF As List"]
    A["input_folder · COMBO<br/>gif_filename · STRING<br/>start_frame · INT<br/>max_frames · INT"] -->|必填| N
    B["input_path · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_folder` | `COMBO` | 下拉选项 |
| 必填 | `gif_filename` | `STRING` | 文本 |
| 必填 | `start_frame` | `INT` | 0 ～ 99999 |
| 必填 | `max_frames` | `INT` | 1 ～ 99999 |
| 可选 | `input_path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `MASK` | `MASK` | 列表 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-42"></a>

### ⌨️ CR Load Image List

工作流标识 `CR Load Image List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

```mermaid
flowchart LR
    N["CR Load Image List"]
    A["input_folder · COMBO<br/>start_index · INT<br/>max_images · INT"] -->|必填| N
    B["input_path · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_folder` | `COMBO` | 下拉选项 |
| 必填 | `start_index` | `INT` | 0 ～ 9999 |
| 必填 | `max_images` | `INT` | 1 ～ 9999 |
| 可选 | `input_path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-43"></a>

### ⌨️ CR Load Image List Plus

工作流标识 `CR Load Image List Plus`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

```mermaid
flowchart LR
    N["CR Load Image List Plus"]
    A["input_folder · COMBO<br/>start_index · INT<br/>max_images · INT"] -->|必填| N
    B["input_path · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>index · INT<br/>filename · STRING<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_folder` | `COMBO` | 下拉选项 |
| 必填 | `start_index` | `INT` | 0 ～ 99999 |
| 必填 | `max_images` | `INT` | 1 ～ 99999 |
| 可选 | `input_path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `MASK` | `MASK` | 列表 |
| 输出 3 | `index` | `INT` | 列表 |
| 输出 4 | `filename` | `STRING` | 列表 |
| 输出 5 | `width` | `INT` | 整数 |
| 输出 6 | `height` | `INT` | 整数 |
| 输出 7 | `list_length` | `INT` | 整数 |
| 输出 8 | `show_help` | `STRING` | 文本 |

<a name="node-44"></a>

### 🛠️ CR Batch Images From List

工作流标识 `CR Batch Images From List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Batch Images From List"]
    A["image_list · IMAGE"] -->|必填| N
    N -->|输出| Z["image_batch · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_list` | `IMAGE` | 图像批次 |
| 输出 1 | `image_batch` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-45"></a>

### 🛠️ CR Intertwine Lists

工作流标识 `CR Intertwine Lists`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Intertwine Lists"]
    A["list1 · STRING<br/>list2 · STRING"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `list1` | `STRING` | 接线输入 |
| 必填 | `list2` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-46"></a>

### 🛠️ CR Repeater

工作流标识 `CR Repeater`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Repeater"]
    A["input_data · *<br/>repeats · INT"] -->|必填| N
    N -->|输出| Z["list · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_data` | `*` | 通配类型 |
| 必填 | `repeats` | `INT` | 1 ～ 99999 |
| 输出 1 | `list` | `*` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-47"></a>

### 🛠️ CR Text List To String

工作流标识 `CR Text List To String`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

```mermaid
flowchart LR
    N["CR Text List To String"]
    A["text_list · STRING"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_list` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-48"></a>

### 🛠️ CR XY Product

工作流标识 `CR XY Product`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

```mermaid
flowchart LR
    N["CR XY Product"]
    A["text_x · STRING<br/>text_y · STRING"] -->|必填| N
    N -->|输出| Z["x_values · *<br/>y_values · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_x` | `STRING` | 文本 |
| 必填 | `text_y` | `STRING` | 文本 |
| 输出 1 | `x_values` | `*` | 列表 |
| 输出 2 | `y_values` | `*` | 列表 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-49"></a>

### ⚙️ CR Combine Prompt

工作流标识 `CR Combine Prompt`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

```mermaid
flowchart LR
    N["CR Combine Prompt"]
    B["part1 · STRING<br/>part2 · STRING<br/>part3 · STRING<br/>part4 · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["prompt · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `part1` | `STRING` | 文本 |
| 可选 | `part2` | `STRING` | 文本 |
| 可选 | `part3` | `STRING` | 文本 |
| 可选 | `part4` | `STRING` | 文本 |
| 可选 | `separator` | `STRING` | 文本 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-50"></a>

### ⚙️ CR Conditioning Mixer

工作流标识 `CR Conditioning Mixer`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

```mermaid
flowchart LR
    N["CR Conditioning Mixer"]
    A["conditioning_1 · CONDITIONING<br/>conditioning_2 · CONDITIONING<br/>mix_method · COMBO<br/>average_strength · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning_1` | `CONDITIONING` | 条件数据 |
| 必填 | `conditioning_2` | `CONDITIONING` | 条件数据 |
| 必填 | `mix_method` | `COMBO` | 下拉选项 |
| 必填 | `average_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
