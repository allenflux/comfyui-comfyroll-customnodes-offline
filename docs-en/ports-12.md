# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-11.md) · [Next](ports-13.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🌁 CR Diamond Panel](#node-111) | `CR Diamond Panel` | 2 / 0 | `IMAGE` · `STRING` |
| [🌁 CR Feathered Border](#node-112) | `CR Feathered Border` | 7 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Half Drop Panel](#node-113) | `CR Half Drop Panel` | 2 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Border](#node-114) | `CR Image Border` | 8 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Grid Panel](#node-115) | `CR Image Grid Panel` | 6 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Panel](#node-116) | `CR Image Panel` | 6 / 4 | `IMAGE` · `STRING` |
| [🌁 CR Overlay Transparent Image](#node-117) | `CR Overlay Transparent Image` | 7 / 0 | `IMAGE` |
| [🌁 CR Page Layout](#node-118) | `CR Page Layout` | 15 / 3 | `IMAGE` · `STRING` |
| [🌁 CR Simple Text Panel](#node-119) | `CR Simple Text Panel` | 11 / 2 | `IMAGE` · `STRING` |
| [🟥 CR Binary Pattern](#node-120) | `CR Binary Pattern` | 10 / 4 | `IMAGE` · `STRING` |

<a name="node-111"></a>

### 🌁 CR Diamond Panel

Workflow ID `CR Diamond Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Diamond Panel · wiring diagram](../docs-cn/art/node-111.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `pattern` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-112"></a>

### 🌁 CR Feathered Border

Workflow ID `CR Feathered Border` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Feathered Border · wiring diagram](../docs-cn/art/node-112.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `top_thickness` | `INT` | 0 to 4096 |
| Required | `bottom_thickness` | `INT` | 0 to 4096 |
| Required | `left_thickness` | `INT` | 0 to 4096 |
| Required | `right_thickness` | `INT` | 0 to 4096 |
| Required | `border_color` | `COMBO` | Dropdown |
| Required | `feather_amount` | `INT` | 0 to 1024 |
| Optional | `border_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-113"></a>

### 🌁 CR Half Drop Panel

Workflow ID `CR Half Drop Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Half Drop Panel · wiring diagram](../docs-cn/art/node-113.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `pattern` | `COMBO` | Dropdown |
| Optional | `drop_percentage` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-114"></a>

### 🌁 CR Image Border

Workflow ID `CR Image Border` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Border · wiring diagram](../docs-cn/art/node-114.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `top_thickness` | `INT` | 0 to 4096 |
| Required | `bottom_thickness` | `INT` | 0 to 4096 |
| Required | `left_thickness` | `INT` | 0 to 4096 |
| Required | `right_thickness` | `INT` | 0 to 4096 |
| Required | `border_color` | `COMBO` | Dropdown |
| Required | `outline_thickness` | `INT` | 0 to 1024 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Optional | `border_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-115"></a>

### 🌁 CR Image Grid Panel

Workflow ID `CR Image Grid Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Grid Panel · wiring diagram](../docs-cn/art/node-115.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `border_thickness` | `INT` | 0 to 1024 |
| Required | `border_color` | `COMBO` | Dropdown |
| Required | `outline_thickness` | `INT` | 0 to 1024 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Required | `max_columns` | `INT` | 0 to 256 |
| Optional | `border_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-116"></a>

### 🌁 CR Image Panel

Workflow ID `CR Image Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Panel · wiring diagram](../docs-cn/art/node-116.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_1` | `IMAGE` | Image batch |
| Required | `border_thickness` | `INT` | 0 to 1024 |
| Required | `border_color` | `COMBO` | Dropdown |
| Required | `outline_thickness` | `INT` | 0 to 1024 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Required | `layout_direction` | `COMBO` | Dropdown |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `border_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-117"></a>

### 🌁 CR Overlay Transparent Image

Workflow ID `CR Overlay Transparent Image` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Overlay Transparent Image · wiring diagram](../docs-cn/art/node-117.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `back_image` | `IMAGE` | Image batch |
| Required | `overlay_image` | `IMAGE` | Image batch |
| Required | `transparency` | `FLOAT` | 0.0 to 1.0 |
| Required | `offset_x` | `INT` | -4096 to 4096 |
| Required | `offset_y` | `INT` | -4096 to 4096 |
| Required | `rotation_angle` | `FLOAT` | -360.0 to 360.0 |
| Required | `overlay_scale_factor` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-118"></a>

### 🌁 CR Page Layout

Workflow ID `CR Page Layout` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Page Layout · wiring diagram](../docs-cn/art/node-118.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `layout_options` | `COMBO` | Dropdown |
| Required | `image_panel` | `IMAGE` | Image batch |
| Required | `header_height` | `INT` | 0 to 1024 |
| Required | `header_text` | `STRING` | Text |
| Required | `header_align` | `COMBO` | Dropdown |
| Required | `footer_height` | `INT` | 0 to 1024 |
| Required | `footer_text` | `STRING` | Text |
| Required | `footer_align` | `COMBO` | Dropdown |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `header_font_size` | `INT` | 0 to 1024 |
| Required | `footer_font_size` | `INT` | 0 to 1024 |
| Required | `border_thickness` | `INT` | 0 to 1024 |
| Required | `border_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Optional | `font_color_hex` | `STRING` | Text |
| Optional | `border_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-119"></a>

### 🌁 CR Simple Text Panel

Workflow ID `CR Simple Text Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Simple Text Panel · wiring diagram](../docs-cn/art/node-119.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `panel_width` | `INT` | 8 to 4096 |
| Required | `panel_height` | `INT` | 8 to 4096 |
| Required | `text` | `STRING` | Text |
| Required | `font_name` | `COMBO` | Dropdown |
| Required | `font_color` | `COMBO` | Dropdown |
| Required | `font_size` | `INT` | 0 to 1024 |
| Required | `font_outline_thickness` | `INT` | 0 to 50 |
| Required | `font_outline_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `align` | `COMBO` | Dropdown |
| Required | `justify` | `COMBO` | Dropdown |
| Optional | `font_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-120"></a>

### 🟥 CR Binary Pattern

Workflow ID `CR Binary Pattern` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟥 CR Binary Pattern · wiring diagram](../docs-cn/art/node-120.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `binary_pattern` | `STRING` | Text |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `color_0` | `COMBO` | Dropdown |
| Required | `color_1` | `COMBO` | Dropdown |
| Required | `outline_thickness` | `INT` | 0 to 1024 |
| Required | `outline_color` | `COMBO` | Dropdown |
| Required | `jitter_distance` | `INT` | 0 to 1024 |
| Required | `bias` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bg_color_hex` | `STRING` | Text |
| Optional | `color0_hex` | `STRING` | Text |
| Optional | `color1_hex` | `STRING` | Text |
| Optional | `outline_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-11.md) · [Next](ports-13.md)
