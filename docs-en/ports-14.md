# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-13.md) · [Next](ports-15.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎨 CR Color Tint](#node-131) | `CR Color Tint` | 3 / 1 | `IMAGE` · `STRING` |
| [🎨 CR Vignette Filter](#node-132) | `CR Vignette Filter` | 7 / 0 | `IMAGE` · `MASK` · `STRING` |
| [🎨 Halftone Filter](#node-133) | `CR Halftone Filter` | 12 / 0 | `IMAGE` · `STRING` |
| [📱 CR Comic Panel Templates](#node-134) | `CR Comic Panel Templates` | 9 / 5 | `IMAGE` · `STRING` |
| [📱 CR Seamless Checker](#node-135) | `CR Seamless Checker` | 3 / 0 | `STRING` |
| [📱 CR Simple Banner](#node-136) | `CR Simple Banner` | 8 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Image Compare](#node-137) | `CR Simple Image Compare` | 7 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Meme Template](#node-138) | `CR Simple Meme Template` | 10 / 2 | `IMAGE` · `STRING` |
| [📱 CR Thumbnail Preview](#node-139) | `CR Thumbnail Preview` | 3 / 0 | `STRING` |
| [🔤 CR Overlay Text](#node-140) | `CR Overlay Text` | 13 / 1 | `IMAGE` · `STRING` |

<a name="node-131"></a>

### 🎨 CR Color Tint

Workflow ID `CR Color Tint` · Menu `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

![🎨 CR Color Tint · wiring diagram](../docs-cn/art/node-131.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.1 to 1.0 |
| Required | `mode` | `COMBO` | Dropdown |
| Optional | `tint_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-132"></a>

### 🎨 CR Vignette Filter

Workflow ID `CR Vignette Filter` · Menu `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

![🎨 CR Vignette Filter · wiring diagram](../docs-cn/art/node-132.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `vignette_shape` | `COMBO` | Dropdown |
| Required | `feather_amount` | `INT` | 0 to 1024 |
| Required | `x_offset` | `INT` | -2048 to 2048 |
| Required | `y_offset` | `INT` | -2048 to 2048 |
| Required | `zoom` | `FLOAT` | 0.0 to 10.0 |
| Required | `reverse` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-133"></a>

### 🎨 Halftone Filter

Workflow ID `CR Halftone Filter` · Menu `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

![🎨 Halftone Filter · wiring diagram](../docs-cn/art/node-133.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `dot_size` | `INT` | 1 to 30 |
| Required | `dot_shape` | `COMBO` | Dropdown |
| Required | `resolution` | `COMBO` | Dropdown |
| Required | `angle_c` | `INT` | 0 to 360 |
| Required | `angle_m` | `INT` | 0 to 360 |
| Required | `angle_y` | `INT` | 0 to 360 |
| Required | `angle_k` | `INT` | 0 to 360 |
| Required | `greyscale` | `BOOLEAN` | Boolean |
| Required | `antialias` | `BOOLEAN` | Boolean |
| Required | `antialias_scale` | `INT` | 1 to 4 |
| Required | `border_blending` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-134"></a>

### 📱 CR Comic Panel Templates

Workflow ID `CR Comic Panel Templates` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Comic Panel Templates · wiring diagram](../docs-cn/art/node-134.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `page_width` | `INT` | 8 to 4096 |
| Required | `page_height` | `INT` | 8 to 4096 |
| Required | `template` | `COMBO` | Dropdown |
| Required | `reading_direction` | `COMBO` | Dropdown |
| Required | `border_thickness` | `INT` | 0 to 1024 |
| Required | `outline_thickness` | `INT` | 0 to 1024 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Required | `panel_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Optional | `images` | `IMAGE` | Image batch |
| Optional | `custom_panel_layout` | `STRING` | Text |
| Optional | `outline_color_hex` | `STRING` | Text |
| Optional | `panel_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-135"></a>

### 📱 CR Seamless Checker

Workflow ID `CR Seamless Checker` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Seamless Checker · wiring diagram](../docs-cn/art/node-135.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `rescale_factor` | `FLOAT` | 0.1 to 1.0 |
| Required | `grid_options` | `COMBO` | Dropdown |
| Output 1 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-136"></a>

### 📱 CR Simple Banner

Workflow ID `CR Simple Banner` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Simple Banner · wiring diagram](../docs-cn/art/node-136.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `banner_text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `max_font_size` | `INT` | 20 to 2048 |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `outline_thickness` | `INT` | 0 to 500 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Required | `margin_size` | `INT` | 0 to 500 |
| Optional | `font_color_hex` | `STRING` | Text |
| Optional | `outline_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-137"></a>

### 📱 CR Simple Image Compare

Workflow ID `CR Simple Image Compare` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Simple Image Compare · wiring diagram](../docs-cn/art/node-137.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text1` | `STRING` | Text |
| Required | `text2` | `STRING` | Text |
| Required | `footer_height` | `INT` | 0 to 1024 |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 0 to 1024 |
| Required | `mode` | `COMBO` | `normal` / `dark` |
| Required | `border_thickness` | `INT` | 0 to 1024 |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `image2` | `IMAGE` | Image batch |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-138"></a>

### 📱 CR Simple Meme Template

Workflow ID `CR Simple Meme Template` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Simple Meme Template · wiring diagram](../docs-cn/art/node-138.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `text_top` | `STRING` | Text |
| Required | `text_bottom` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `max_font_size` | `INT` | 20 to 2048 |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `font_outline` | `COMBO` | Dropdown |
| Required | `bar_color` | `COMBO` | Dropdown |
| Required | `bar_options` | `COMBO` | Dropdown |
| Optional | `font_color_hex` | `STRING` | Text |
| Optional | `bar_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-139"></a>

### 📱 CR Thumbnail Preview

Workflow ID `CR Thumbnail Preview` · Menu `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

![📱 CR Thumbnail Preview · wiring diagram](../docs-cn/art/node-139.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `rescale_factor` | `FLOAT` | 0.1 to 1.0 |
| Required | `max_columns` | `INT` | 0 to 256 |
| Output 1 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-140"></a>

### 🔤 CR Overlay Text

Workflow ID `CR Overlay Text` · Menu `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

![🔤 CR Overlay Text · wiring diagram](../docs-cn/art/node-140.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 1 to 1024 |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `align` | `COMBO` | Dropdown |
| Required | `justify` | `COMBO` | Dropdown |
| Required | `margins` | `INT` | -1024 to 1024 |
| Required | `line_spacing` | `INT` | -1024 to 1024 |
| Required | `position_x` | `INT` | -4096 to 4096 |
| Required | `position_y` | `INT` | -4096 to 4096 |
| Required | `rotation_angle` | `FLOAT` | -360.0 to 360.0 |
| Required | `rotation_options` | `COMBO` | Dropdown |
| Optional | `font_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-13.md) · [Next](ports-15.md)
