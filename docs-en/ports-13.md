# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-12.md) · [Next](ports-14.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🟥 CR Simple Binary Pattern](#node-121) | `CR Simple Binary Pattern` | 3 / 0 | `IMAGE` · `STRING` |
| [🟦 CR Checker Pattern](#node-122) | `CR Checker Pattern` | 7 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Colors](#node-123) | `CR Starburst Colors` | 9 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Lines](#node-124) | `CR Starburst Lines` | 10 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Color Gradient](#node-125) | `CR Color Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Radial Gradient](#node-126) | `CR Radial Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟩 CR Polygons](#node-127) | `CR Polygons` | 9 / 3 | `IMAGE` · `STRING` |
| [🟪 CR Style Bars](#node-128) | `CR Style Bars` | 6 / 0 | `IMAGE` · `STRING` |
| [🟫 CR Color Bars](#node-129) | `CR Color Bars` | 8 / 2 | `IMAGE` · `STRING` |
| [🟫 CR Halftone Grid](#node-130) | `CR Halftone Grid` | 8 / 1 | `IMAGE` · `STRING` |

<a name="node-121"></a>

### 🟥 CR Simple Binary Pattern

Workflow ID `CR Simple Binary Pattern` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟥 CR Simple Binary Pattern · wiring diagram](../docs-cn/art/node-121.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `binary_pattern` | `STRING` | Text |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-122"></a>

### 🟦 CR Checker Pattern

Workflow ID `CR Checker Pattern` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟦 CR Checker Pattern · wiring diagram](../docs-cn/art/node-122.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `regular` / `stepped` |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `color_1` | `COMBO` | Dropdown |
| Required | `color_2` | `COMBO` | Dropdown |
| Required | `grid_frequency` | `INT` | 1 to 200 |
| Required | `step` | `INT` | 2 to 200 |
| Optional | `color1_hex` | `STRING` | Text |
| Optional | `color2_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-123"></a>

### 🟧 CR Starburst Colors

Workflow ID `CR Starburst Colors` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟧 CR Starburst Colors · wiring diagram](../docs-cn/art/node-123.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `num_triangles` | `INT` | 1 to 512 |
| Required | `color_1` | `COMBO` | Dropdown |
| Required | `color_2` | `COMBO` | Dropdown |
| Required | `center_x` | `INT` | 0 to 512 |
| Required | `center_y` | `INT` | 0 to 512 |
| Required | `rotation` | `FLOAT` | 0 to 720 |
| Required | `bbox_factor` | `FLOAT` | 0 to 2 |
| Optional | `color1_hex` | `STRING` | Text |
| Optional | `color2_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-124"></a>

### 🟧 CR Starburst Lines

Workflow ID `CR Starburst Lines` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟧 CR Starburst Lines · wiring diagram](../docs-cn/art/node-124.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `num_lines` | `INT` | 1 to 500 |
| Required | `line_length` | `FLOAT` | 0 to 100 |
| Required | `line_width` | `INT` | 1 to 512 |
| Required | `line_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `center_x` | `INT` | 0 to 1024 |
| Required | `center_y` | `INT` | 0 to 1024 |
| Required | `rotation` | `FLOAT` | 0 to 720 |
| Optional | `line_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-125"></a>

### 🟨 CR Color Gradient

Workflow ID `CR Color Gradient` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟨 CR Color Gradient · wiring diagram](../docs-cn/art/node-125.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `start_color` | `COMBO` | Dropdown |
| Required | `end_color` | `COMBO` | Dropdown |
| Required | `gradient_distance` | `FLOAT` | 0 to 2 |
| Required | `linear_transition` | `FLOAT` | 0 to 1 |
| Required | `orientation` | `COMBO` | Dropdown |
| Optional | `start_color_hex` | `STRING` | Text |
| Optional | `end_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-126"></a>

### 🟨 CR Radial Gradient

Workflow ID `CR Radial Gradient` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟨 CR Radial Gradient · wiring diagram](../docs-cn/art/node-126.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `start_color` | `COMBO` | Dropdown |
| Required | `end_color` | `COMBO` | Dropdown |
| Required | `gradient_distance` | `FLOAT` | 0 to 2 |
| Required | `radial_center_x` | `FLOAT` | 0 to 1 |
| Required | `radial_center_y` | `FLOAT` | 0 to 1 |
| Optional | `start_color_hex` | `STRING` | Text |
| Optional | `end_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_Help` | `STRING` | Text |

<a name="node-127"></a>

### 🟩 CR Polygons

Workflow ID `CR Polygons` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟩 CR Polygons · wiring diagram](../docs-cn/art/node-127.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `hexagons` / `triangles` |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `rows` | `INT` | 1 to 512 |
| Required | `columns` | `INT` | 1 to 512 |
| Required | `face_color` | `COMBO` | Dropdown |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `line_color` | `COMBO` | Dropdown |
| Required | `line_width` | `INT` | 0 to 512 |
| Optional | `face_color_hex` | `STRING` | Text |
| Optional | `bg_color_hex` | `STRING` | Text |
| Optional | `line_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-128"></a>

### 🟪 CR Style Bars

Workflow ID `CR Style Bars` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟪 CR Style Bars · wiring diagram](../docs-cn/art/node-128.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `color bars` / `sin wave` / `gradient bars` |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `bar_style` | `COMBO` | Dropdown |
| Required | `orientation` | `COMBO` | Dropdown |
| Required | `bar_frequency` | `INT` | 1 to 200 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-129"></a>

### 🟫 CR Color Bars

Workflow ID `CR Color Bars` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟫 CR Color Bars · wiring diagram](../docs-cn/art/node-129.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `color_1` | `COMBO` | Dropdown |
| Required | `color_2` | `COMBO` | Dropdown |
| Required | `orientation` | `COMBO` | Dropdown |
| Required | `bar_frequency` | `INT` | 1 to 200 |
| Required | `offset` | `FLOAT` | 0 to 20 |
| Optional | `color1_hex` | `STRING` | Text |
| Optional | `color2_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-130"></a>

### 🟫 CR Halftone Grid

Workflow ID `CR Halftone Grid` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟫 CR Halftone Grid · wiring diagram](../docs-cn/art/node-130.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `dot_style` | `COMBO` | Dropdown |
| Required | `reverse_dot_style` | `COMBO` | Dropdown |
| Required | `dot_frequency` | `INT` | 1 to 200 |
| Required | `background_color` | `COMBO` | Dropdown |
| Required | `x_pos` | `FLOAT` | 0 to 1 |
| Required | `y_pos` | `FLOAT` | 0 to 1 |
| Optional | `bg_color_hex` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-12.md) · [Next](ports-14.md)
