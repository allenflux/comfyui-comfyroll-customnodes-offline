# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-13.md)　·　[下一页](ports-15.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Color Tint`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

```mermaid
flowchart LR
    N["CR Color Tint"]
    A["image · IMAGE<br/>strength · FLOAT<br/>mode · COMBO"] -->|必填| N
    B["tint_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.1 ～ 1.0 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 可选 | `tint_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-132"></a>

### 🎨 CR Vignette Filter

工作流标识 `CR Vignette Filter`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

```mermaid
flowchart LR
    N["CR Vignette Filter"]
    A["image · IMAGE<br/>vignette_shape · COMBO<br/>feather_amount · INT<br/>x_offset · INT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `vignette_shape` | `COMBO` | 下拉选项 |
| 必填 | `feather_amount` | `INT` | 0 ～ 1024 |
| 必填 | `x_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `y_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `zoom` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `reverse` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-133"></a>

### 🎨 Halftone Filter

工作流标识 `CR Halftone Filter`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🎨 Filter`

```mermaid
flowchart LR
    N["Halftone Filter"]
    A["image · IMAGE<br/>dot_size · INT<br/>dot_shape · COMBO<br/>resolution · COMBO<br/>另有 8 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `dot_size` | `INT` | 1 ～ 30 |
| 必填 | `dot_shape` | `COMBO` | 下拉选项 |
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 必填 | `angle_c` | `INT` | 0 ～ 360 |
| 必填 | `angle_m` | `INT` | 0 ～ 360 |
| 必填 | `angle_y` | `INT` | 0 ～ 360 |
| 必填 | `angle_k` | `INT` | 0 ～ 360 |
| 必填 | `greyscale` | `BOOLEAN` | 布尔值 |
| 必填 | `antialias` | `BOOLEAN` | 布尔值 |
| 必填 | `antialias_scale` | `INT` | 1 ～ 4 |
| 必填 | `border_blending` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-134"></a>

### 📱 CR Comic Panel Templates

工作流标识 `CR Comic Panel Templates`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Comic Panel Templates"]
    A["page_width · INT<br/>page_height · INT<br/>template · COMBO<br/>reading_direction · COMBO<br/>另有 5 项"] -->|必填| N
    B["images · IMAGE<br/>custom_panel_layout · STRING<br/>outline_color_hex · STRING<br/>panel_color_hex · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `page_width` | `INT` | 8 ～ 4096 |
| 必填 | `page_height` | `INT` | 8 ～ 4096 |
| 必填 | `template` | `COMBO` | 下拉选项 |
| 必填 | `reading_direction` | `COMBO` | 下拉选项 |
| 必填 | `border_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 1024 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 必填 | `panel_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 可选 | `images` | `IMAGE` | 图像批次 |
| 可选 | `custom_panel_layout` | `STRING` | 文本 |
| 可选 | `outline_color_hex` | `STRING` | 文本 |
| 可选 | `panel_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-135"></a>

### 📱 CR Seamless Checker

工作流标识 `CR Seamless Checker`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Seamless Checker"]
    A["image · IMAGE<br/>rescale_factor · FLOAT<br/>grid_options · COMBO"] -->|必填| N
    N -->|输出| Z["show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `rescale_factor` | `FLOAT` | 0.1 ～ 1.0 |
| 必填 | `grid_options` | `COMBO` | 下拉选项 |
| 输出 1 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-136"></a>

### 📱 CR Simple Banner

工作流标识 `CR Simple Banner`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Simple Banner"]
    A["image · IMAGE<br/>banner_text · STRING<br/>font_name · COMBO<br/>max_font_size · INT<br/>另有 4 项"] -->|必填| N
    B["font_color_hex · STRING<br/>outline_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `banner_text` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `max_font_size` | `INT` | 20 ～ 2048 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `outline_thickness` | `INT` | 0 ～ 500 |
| 必填 | `outline_color` | `COMBO` | 下拉选项 |
| 必填 | `margin_size` | `INT` | 0 ～ 500 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 可选 | `outline_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-137"></a>

### 📱 CR Simple Image Compare

工作流标识 `CR Simple Image Compare`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Simple Image Compare"]
    A["text1 · STRING<br/>text2 · STRING<br/>footer_height · INT<br/>font_name · COMBO<br/>另有 3 项"] -->|必填| N
    B["image1 · IMAGE<br/>image2 · IMAGE"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text1` | `STRING` | 文本 |
| 必填 | `text2` | `STRING` | 文本 |
| 必填 | `footer_height` | `INT` | 0 ～ 1024 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 0 ～ 1024 |
| 必填 | `mode` | `COMBO` | `normal` / `dark` |
| 必填 | `border_thickness` | `INT` | 0 ～ 1024 |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-138"></a>

### 📱 CR Simple Meme Template

工作流标识 `CR Simple Meme Template`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Simple Meme Template"]
    A["image · IMAGE<br/>preset · COMBO<br/>text_top · STRING<br/>text_bottom · STRING<br/>另有 6 项"] -->|必填| N
    B["font_color_hex · STRING<br/>bar_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `text_top` | `STRING` | 文本 |
| 必填 | `text_bottom` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `max_font_size` | `INT` | 20 ～ 2048 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `font_outline` | `COMBO` | 下拉选项 |
| 必填 | `bar_color` | `COMBO` | 下拉选项 |
| 必填 | `bar_options` | `COMBO` | 下拉选项 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 可选 | `bar_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-139"></a>

### 📱 CR Thumbnail Preview

工作流标识 `CR Thumbnail Preview`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/📱 Template`

```mermaid
flowchart LR
    N["CR Thumbnail Preview"]
    A["image · IMAGE<br/>rescale_factor · FLOAT<br/>max_columns · INT"] -->|必填| N
    N -->|输出| Z["show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `rescale_factor` | `FLOAT` | 0.1 ～ 1.0 |
| 必填 | `max_columns` | `INT` | 0 ～ 256 |
| 输出 1 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-140"></a>

### 🔤 CR Overlay Text

工作流标识 `CR Overlay Text`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Overlay Text"]
    A["image · IMAGE<br/>text · STRING<br/>font_name · COMBO<br/>font_size · INT<br/>另有 9 项"] -->|必填| N
    B["font_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 1 ～ 1024 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `justify` | `COMBO` | 下拉选项 |
| 必填 | `margins` | `INT` | -1024 ～ 1024 |
| 必填 | `line_spacing` | `INT` | -1024 ～ 1024 |
| 必填 | `position_x` | `INT` | -4096 ～ 4096 |
| 必填 | `position_y` | `INT` | -4096 ～ 4096 |
| 必填 | `rotation_angle` | `FLOAT` | -360.0 ～ 360.0 |
| 必填 | `rotation_options` | `COMBO` | 下拉选项 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-13.md)　·　[下一页](ports-15.md)
