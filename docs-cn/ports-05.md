# Comfyroll Custom Nodes · 接线图册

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

![⌨️ CR Load GIF As List · 接线图](art/node-041.svg)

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

![⌨️ CR Load Image List · 接线图](art/node-042.svg)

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

![⌨️ CR Load Image List Plus · 接线图](art/node-043.svg)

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

![🛠️ CR Batch Images From List · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_list` | `IMAGE` | 图像批次 |
| 输出 1 | `image_batch` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-45"></a>

### 🛠️ CR Intertwine Lists

工作流标识 `CR Intertwine Lists`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Intertwine Lists · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `list1` | `STRING` | 接线输入 |
| 必填 | `list2` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-46"></a>

### 🛠️ CR Repeater

工作流标识 `CR Repeater`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Repeater · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_data` | `*` | 通配类型 |
| 必填 | `repeats` | `INT` | 1 ～ 99999 |
| 输出 1 | `list` | `*` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-47"></a>

### 🛠️ CR Text List To String

工作流标识 `CR Text List To String`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Text List To String · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_list` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-48"></a>

### 🛠️ CR XY Product

工作流标识 `CR XY Product`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR XY Product · 接线图](art/node-048.svg)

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

![⚙️ CR Combine Prompt · 接线图](art/node-049.svg)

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

![⚙️ CR Conditioning Mixer · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning_1` | `CONDITIONING` | 条件数据 |
| 必填 | `conditioning_2` | `CONDITIONING` | 条件数据 |
| 必填 | `mix_method` | `COMBO` | 下拉选项 |
| 必填 | `average_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
