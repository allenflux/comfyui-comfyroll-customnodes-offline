# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Load GIF As List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

![⌨️ CR Load GIF As List · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_folder` | `COMBO` | Dropdown |
| Required | `gif_filename` | `STRING` | Text |
| Required | `start_frame` | `INT` | 0 to 99999 |
| Required | `max_frames` | `INT` | 1 to 99999 |
| Optional | `input_path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `MASK` | `MASK` | List |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-42"></a>

### ⌨️ CR Load Image List

Workflow ID `CR Load Image List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

![⌨️ CR Load Image List · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_folder` | `COMBO` | Dropdown |
| Required | `start_index` | `INT` | 0 to 9999 |
| Required | `max_images` | `INT` | 1 to 9999 |
| Optional | `input_path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-43"></a>

### ⌨️ CR Load Image List Plus

Workflow ID `CR Load Image List Plus` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

![⌨️ CR Load Image List Plus · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_folder` | `COMBO` | Dropdown |
| Required | `start_index` | `INT` | 0 to 99999 |
| Required | `max_images` | `INT` | 1 to 99999 |
| Optional | `input_path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `MASK` | `MASK` | List |
| Output 3 | `index` | `INT` | List |
| Output 4 | `filename` | `STRING` | List |
| Output 5 | `width` | `INT` | Integer |
| Output 6 | `height` | `INT` | Integer |
| Output 7 | `list_length` | `INT` | Integer |
| Output 8 | `show_help` | `STRING` | Text |

<a name="node-44"></a>

### 🛠️ CR Batch Images From List

Workflow ID `CR Batch Images From List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Batch Images From List · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_list` | `IMAGE` | Image batch |
| Output 1 | `image_batch` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-45"></a>

### 🛠️ CR Intertwine Lists

Workflow ID `CR Intertwine Lists` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Intertwine Lists · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `list1` | `STRING` | Connected input |
| Required | `list2` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-46"></a>

### 🛠️ CR Repeater

Workflow ID `CR Repeater` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Repeater · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_data` | `*` | Wildcard |
| Required | `repeats` | `INT` | 1 to 99999 |
| Output 1 | `list` | `*` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-47"></a>

### 🛠️ CR Text List To String

Workflow ID `CR Text List To String` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR Text List To String · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_list` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-48"></a>

### 🛠️ CR XY Product

Workflow ID `CR XY Product` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils`

![🛠️ CR XY Product · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_x` | `STRING` | Text |
| Required | `text_y` | `STRING` | Text |
| Output 1 | `x_values` | `*` | List |
| Output 2 | `y_values` | `*` | List |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-49"></a>

### ⚙️ CR Combine Prompt

Workflow ID `CR Combine Prompt` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Combine Prompt · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `part1` | `STRING` | Text |
| Optional | `part2` | `STRING` | Text |
| Optional | `part3` | `STRING` | Text |
| Optional | `part4` | `STRING` | Text |
| Optional | `separator` | `STRING` | Text |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-50"></a>

### ⚙️ CR Conditioning Mixer

Workflow ID `CR Conditioning Mixer` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Conditioning Mixer · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning_1` | `CONDITIONING` | Conditioning |
| Required | `conditioning_2` | `CONDITIONING` | Conditioning |
| Required | `mix_method` | `COMBO` | Dropdown |
| Required | `average_strength` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
