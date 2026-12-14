# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-11.md)　·　[下一页](ports-13.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Diamond Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Diamond Panel · 接线图](art/node-111.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `pattern` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-112"></a>

### 🌁 CR Feathered Border

工作流标识 `CR Feathered Border`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Feathered Border · 接线图](art/node-112.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `top_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `bottom_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `left_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `right_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `border_color` | `COMBO` | 下拉选项 |
| 必填 | `feather_amount` | `INT` | 0 ～ 1024 |
| 可选 | `border_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-113"></a>

### 🌁 CR Half Drop Panel

工作流标识 `CR Half Drop Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Half Drop Panel · 接线图](art/node-113.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `pattern` | `COMBO` | 下拉选项 |
| 可选 | `drop_percentage` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-114"></a>

### 🌁 CR Image Border

工作流标识 `CR Image Border`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Border · 接线图](art/node-114.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `top_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `bottom_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `left_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `right_thickness` | `INT` | 0 ～ 4096 |
| 必填 | `border_color` | `COMBO` | 下拉选项 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 可选 | `border_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-115"></a>

### 🌁 CR Image Grid Panel

工作流标识 `CR Image Grid Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Grid Panel · 接线图](art/node-115.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `border_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `border_color` | `COMBO` | 下拉选项 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 必填 | `max_columns` | `INT` | 0 ～ 256 |
| 可选 | `border_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-116"></a>

### 🌁 CR Image Panel

工作流标识 `CR Image Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Image Panel · 接线图](art/node-116.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_1` | `IMAGE` | 图像批次 |
| 必填 | `border_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `border_color` | `COMBO` | 下拉选项 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 必填 | `layout_direction` | `COMBO` | 下拉选项 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `border_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-117"></a>

### 🌁 CR Overlay Transparent Image

工作流标识 `CR Overlay Transparent Image`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Overlay Transparent Image · 接线图](art/node-117.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `back_image` | `IMAGE` | 图像批次 |
| 必填 | `overlay_image` | `IMAGE` | 图像批次 |
| 必填 | `transparency` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `offset_x` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_y` | `INT` | -4096 ～ 4096 |
| 必填 | `rotation_angle` | `FLOAT` | -360.0 ～ 360.0 |
| 必填 | `overlay_scale_factor` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-118"></a>

### 🌁 CR Page Layout

工作流标识 `CR Page Layout`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Page Layout · 接线图](art/node-118.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `layout_options` | `COMBO` | 下拉选项 |
| 必填 | `image_panel` | `IMAGE` | 图像批次 |
| 必填 | `header_height` | `INT` | 0 ～ 1024 |
| 必填 | `header_text` | `STRING` | 文本 |
| 必填 | `header_align` | `COMBO` | 下拉选项 |
| 必填 | `footer_height` | `INT` | 0 ～ 1024 |
| 必填 | `footer_text` | `STRING` | 文本 |
| 必填 | `footer_align` | `COMBO` | 下拉选项 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `header_font_size` | `INT` | 0 ～ 1024 |
| 必填 | `footer_font_size` | `INT` | 0 ～ 1024 |
| 必填 | `border_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `border_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 可选 | `border_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-119"></a>

### 🌁 CR Simple Text Panel

工作流标识 `CR Simple Text Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Simple Text Panel · 接线图](art/node-119.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `panel_width` | `INT` | 8 ～ 4096 |
| 必填 | `panel_height` | `INT` | 8 ～ 4096 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 0 ～ 1024 |
| 必填 | `font_outline_thickness` | `INT` | 0 ～ 50 |
| 必填 | `font_outline_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `justify` | `COMBO` | 下拉选项 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-120"></a>

### 🟥 CR Binary Pattern

工作流标识 `CR Binary Pattern`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

![🟥 CR Binary Pattern · 接线图](art/node-120.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `binary_pattern` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `color_0` | `COMBO` | 下拉选项 |
| 必填 | `color_1` | `COMBO` | 下拉选项 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 必填 | `jitter_distance` | `INT` | 0 ～ 1024 |
| 必填 | `bias` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 可选 | `color0_hex` | `STRING` | 文本 |
| 可选 | `color1_hex` | `STRING` | 文本 |
| 可选 | `outline_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-11.md)　·　[下一页](ports-13.md)
