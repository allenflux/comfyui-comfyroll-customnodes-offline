# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-15.md) · [Next](ports-17.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⚙️ CR Integer Multiple](#node-151) | `CR Integer Multiple` | 2 / 0 | `INT` · `STRING` |
| [⚙️ CR Math Operation](#node-152) | `CR Math Operation` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Select ISO Size](#node-153) | `CR Select ISO Size` | 1 / 0 | `INT` · `STRING` |
| [⚙️ CR Select Resize Method](#node-154) | `CR Select Resize Method` | 1 / 0 | `*` · `STRING` |
| [⚙️ CR Value](#node-155) | `CR Value` | 1 / 0 | `FLOAT` · `INT` · `STRING` |
| [🎲 CR Random Hex Color](#node-156) | `CR Random Hex Color` | 1 / 0 | `STRING` |
| [🎲 CR Random Multiline Colors](#node-157) | `CR Random Multiline Colors` | 3 / 0 | `STRING` |
| [🎲 CR Random Multiline Values](#node-158) | `CR Random Multiline Values` | 6 / 0 | `*` · `STRING` |
| [🎲 CR Random Panel Codes](#node-159) | `CR Random Panel Codes` | 4 / 0 | `STRING` |
| [🎲 CR Random RGB](#node-160) | `CR Random RGB` | 1 / 0 | `STRING` |

<a name="node-151"></a>

### ⚙️ CR Integer Multiple

Workflow ID `CR Integer Multiple` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Integer Multiple · wiring diagram](../docs-cn/art/node-151.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `integer` | `INT` | Integer |
| Required | `multiple` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-152"></a>

### ⚙️ CR Math Operation

Workflow ID `CR Math Operation` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Math Operation · wiring diagram](../docs-cn/art/node-152.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `operation` | `COMBO` | `sin` / `cos` / `tan` / `sqrt` / `exp` / `log` / `neg` / `abs` |
| Required | `decimal_places` | `INT` | 0 to 10 |
| Output 1 | `a` | `FLOAT` | Float |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-153"></a>

### ⚙️ CR Select ISO Size

Workflow ID `CR Select ISO Size` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Select ISO Size · wiring diagram](../docs-cn/art/node-153.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `iso_size` | `COMBO` | Dropdown |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-154"></a>

### ⚙️ CR Select Resize Method

Workflow ID `CR Select Resize Method` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Select Resize Method · wiring diagram](../docs-cn/art/node-154.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `method` | `COMBO` | `Fit` / `Crop` |
| Output 1 | `method` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-155"></a>

### ⚙️ CR Value

Workflow ID `CR Value` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Value · wiring diagram](../docs-cn/art/node-155.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `INT` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-156"></a>

### 🎲 CR Random Hex Color

Workflow ID `CR Random Hex Color` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random Hex Color · wiring diagram](../docs-cn/art/node-156.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Output 1 | `hex_color1` | `STRING` | Text |
| Output 2 | `hex_color2` | `STRING` | Text |
| Output 3 | `hex_color3` | `STRING` | Text |
| Output 4 | `hex_color4` | `STRING` | Text |
| Output 5 | `show_help` | `STRING` | Text |

<a name="node-157"></a>

### 🎲 CR Random Multiline Colors

Workflow ID `CR Random Multiline Colors` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random Multiline Colors · wiring diagram](../docs-cn/art/node-157.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Required | `value_type` | `COMBO` | Dropdown |
| Required | `rows` | `INT` | 1 to 2048 |
| Output 1 | `multiline_text` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-158"></a>

### 🎲 CR Random Multiline Values

Workflow ID `CR Random Multiline Values` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random Multiline Values · wiring diagram](../docs-cn/art/node-158.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Required | `value_type` | `COMBO` | Dropdown |
| Required | `rows` | `INT` | 1 to 2048 |
| Required | `string_length` | `INT` | 1 to 1024 |
| Required | `custom_values` | `STRING` | Text |
| Required | `prepend_text` | `STRING` | Text |
| Output 1 | `multiline_text` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-159"></a>

### 🎲 CR Random Panel Codes

Workflow ID `CR Random Panel Codes` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random Panel Codes · wiring diagram](../docs-cn/art/node-159.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Required | `rows` | `INT` | 1 to 2048 |
| Required | `string_length` | `INT` | 1 to 1024 |
| Required | `values` | `STRING` | Text |
| Output 1 | `multiline_text` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-160"></a>

### 🎲 CR Random RGB

Workflow ID `CR Random RGB` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random RGB · wiring diagram](../docs-cn/art/node-160.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Output 1 | `rgb_1` | `STRING` | Text |
| Output 2 | `rgb_2` | `STRING` | Text |
| Output 3 | `rgb_3` | `STRING` | Text |
| Output 4 | `rgb_4` | `STRING` | Text |
| Output 5 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-15.md) · [Next](ports-17.md)
