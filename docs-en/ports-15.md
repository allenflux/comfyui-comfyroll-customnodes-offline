# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-14.md) · [Next](ports-16.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔤️ CR Composite Text](#node-141) | `CR Composite Text` | 13 / 0 | `IMAGE` · `STRING` |
| [🔤️ CR Draw Text](#node-142) | `CR Draw Text` | 15 / 2 | `IMAGE` · `STRING` |
| [🔤️ CR Mask Text](#node-143) | `CR Mask Text` | 13 / 1 | `IMAGE` · `STRING` |
| [🔤️ CR Select Font](#node-144) | `CR Select Font` | 1 / 0 | `*` · `STRING` |
| [🔤️ CR Simple Text Watermark](#node-145) | `CR Simple Text Watermark` | 9 / 1 | `IMAGE` · `STRING` |
| [🔵 CR Random Shape Pattern](#node-146) | `CR Random Shape Pattern` | 6 / 2 | `IMAGE` · `STRING` |
| [🟡 CR Draw Shape](#node-147) | `CR Draw Shape` | 9 / 2 | `IMAGE` · `STRING` |
| [🟢 CR Draw Pie](#node-148) | `CR Draw Pie` | 10 / 2 | `IMAGE` · `STRING` |
| [⚙️ CR Clamp Value](#node-149) | `CR Clamp Value` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Get Parameter From Prompt](#node-150) | `CR Get Parameter From Prompt` | 2 / 0 | `STRING` · `*` · `FLOAT` … |

<a name="node-141"></a>

### 🔤️ CR Composite Text

Workflow ID `CR Composite Text` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤️ CR Composite Text · wiring diagram](../docs-cn/art/node-141.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_text` | `IMAGE` | Image batch |
| Required | `image_background` | `IMAGE` | Image batch |
| Required | `text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 1 to 1024 |
| Required | `align` | `COMBO` | Dropdown |
| Required | `justify` | `COMBO` | Dropdown |
| Required | `margins` | `INT` | -1024 to 1024 |
| Required | `line_spacing` | `INT` | -1024 to 1024 |
| Required | `position_x` | `INT` | -4096 to 4096 |
| Required | `position_y` | `INT` | -4096 to 4096 |
| Required | `rotation_angle` | `FLOAT` | -360.0 to 360.0 |
| Required | `rotation_options` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-142"></a>

### 🔤️ CR Draw Text

Workflow ID `CR Draw Text` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤️ CR Draw Text · wiring diagram](../docs-cn/art/node-142.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_width` | `INT` | 64 to 2048 |
| Required | `image_height` | `INT` | 64 to 2048 |
| Required | `text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 1 to 1024 |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `align` | `COMBO` | Dropdown |
| Required | `justify` | `COMBO` | Dropdown |
| Required | `margins` | `INT` | -1024 to 1024 |
| Required | `line_spacing` | `INT` | -1024 to 1024 |
| Required | `position_x` | `INT` | -4096 to 4096 |
| Required | `position_y` | `INT` | -4096 to 4096 |
| Required | `rotation_angle` | `FLOAT` | -360.0 to 360.0 |
| Required | `rotation_options` | `COMBO` | Dropdown |
| Optional | `font_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-143"></a>

### 🔤️ CR Mask Text

Workflow ID `CR Mask Text` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤️ CR Mask Text · wiring diagram](../docs-cn/art/node-143.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 1 to 1024 |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `align` | `COMBO` | Dropdown |
| Required | `justify` | `COMBO` | Dropdown |
| Required | `margins` | `INT` | -1024 to 1024 |
| Required | `line_spacing` | `INT` | -1024 to 1024 |
| Required | `position_x` | `INT` | -4096 to 4096 |
| Required | `position_y` | `INT` | -4096 to 4096 |
| Required | `rotation_angle` | `FLOAT` | -360.0 to 360.0 |
| Required | `rotation_options` | `COMBO` | Dropdown |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-144"></a>

### 🔤️ CR Select Font

Workflow ID `CR Select Font` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤️ CR Select Font · wiring diagram](../docs-cn/art/node-144.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `font_name` | `COMBO` | Dropdown |
| Output 1 | `font_name` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-145"></a>

### 🔤️ CR Simple Text Watermark

Workflow ID `CR Simple Text Watermark` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤️ CR Simple Text Watermark · wiring diagram](../docs-cn/art/node-145.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `text` | `STRING` | Text |
| Required | `align` | `COMBO` | Dropdown |
| Required | `opacity` | `FLOAT` | 0.0 to 1.0 |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 1 to 1024 |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `x_margin` | `INT` | -1024 to 1024 |
| Required | `y_margin` | `INT` | -1024 to 1024 |
| Optional | `font_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-146"></a>

### 🔵 CR Random Shape Pattern

Workflow ID `CR Random Shape Pattern` · Menu `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

![🔵 CR Random Shape Pattern · wiring diagram](../docs-cn/art/node-146.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `num_rows` | `INT` | 1 to 128 |
| Required | `num_cols` | `INT` | 1 to 128 |
| Required | `color1` | `COMBO` | Dropdown |
| Required | `color2` | `COMBO` | Dropdown |
| Optional | `color1_hex` | `STRING` | Text |
| Optional | `color2_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-147"></a>

### 🟡 CR Draw Shape

Workflow ID `CR Draw Shape` · Menu `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

![🟡 CR Draw Shape · wiring diagram](../docs-cn/art/node-147.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `shape` | `COMBO` | Dropdown |
| Required | `shape_color` | `COMBO` | Dropdown |
| Required | `back_color` | `COMBO` | Dropdown |
| Required | `x_offset` | `INT` | -2048 to 2048 |
| Required | `y_offset` | `INT` | -2048 to 2048 |
| Required | `zoom` | `FLOAT` | 0.0 to 10.0 |
| Required | `rotation` | `FLOAT` | 0.0 to 3600.0 |
| Optional | `shape_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-148"></a>

### 🟢 CR Draw Pie

Workflow ID `CR Draw Pie` · Menu `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

![🟢 CR Draw Pie · wiring diagram](../docs-cn/art/node-148.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `pie_start` | `FLOAT` | 0.0 to 9999.0 |
| Required | `pie_stop` | `FLOAT` | 0.0 to 9999.0 |
| Required | `shape_color` | `COMBO` | Dropdown |
| Required | `back_color` | `COMBO` | Dropdown |
| Required | `x_offset` | `INT` | -2048 to 2048 |
| Required | `y_offset` | `INT` | -2048 to 2048 |
| Required | `zoom` | `FLOAT` | 0.0 to 10.0 |
| Required | `rotation` | `FLOAT` | 0.0 to 3600.0 |
| Optional | `shape_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-149"></a>

### ⚙️ CR Clamp Value

Workflow ID `CR Clamp Value` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Clamp Value · wiring diagram](../docs-cn/art/node-149.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `range_min` | `FLOAT` | Float |
| Required | `range_max` | `FLOAT` | Float |
| Output 1 | `a` | `FLOAT` | Float |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-150"></a>

### ⚙️ CR Get Parameter From Prompt

Workflow ID `CR Get Parameter From Prompt` · Menu `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

![⚙️ CR Get Parameter From Prompt · wiring diagram](../docs-cn/art/node-150.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt` | `STRING` | Connected input |
| Required | `search_string` | `STRING` | Text |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `text` | `*` | Wildcard |
| Output 3 | `float` | `FLOAT` | Float |
| Output 4 | `boolean` | `BOOLEAN` | Boolean |
| Output 5 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-14.md) · [Next](ports-16.md)
