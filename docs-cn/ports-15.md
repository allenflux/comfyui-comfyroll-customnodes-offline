# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-14.md)　·　[下一页](ports-16.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Composite Text`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Composite Text"]
    A["image_text · IMAGE<br/>image_background · IMAGE<br/>text · STRING<br/>font_name · COMBO<br/>另有 9 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_text` | `IMAGE` | 图像批次 |
| 必填 | `image_background` | `IMAGE` | 图像批次 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 1 ～ 1024 |
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `justify` | `COMBO` | 下拉选项 |
| 必填 | `margins` | `INT` | -1024 ～ 1024 |
| 必填 | `line_spacing` | `INT` | -1024 ～ 1024 |
| 必填 | `position_x` | `INT` | -4096 ～ 4096 |
| 必填 | `position_y` | `INT` | -4096 ～ 4096 |
| 必填 | `rotation_angle` | `FLOAT` | -360.0 ～ 360.0 |
| 必填 | `rotation_options` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-142"></a>

### 🔤️ CR Draw Text

工作流标识 `CR Draw Text`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Draw Text"]
    A["image_width · INT<br/>image_height · INT<br/>text · STRING<br/>font_name · COMBO<br/>另有 11 项"] -->|必填| N
    B["font_color_hex · STRING<br/>bg_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_width` | `INT` | 64 ～ 2048 |
| 必填 | `image_height` | `INT` | 64 ～ 2048 |
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 1 ～ 1024 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `justify` | `COMBO` | 下拉选项 |
| 必填 | `margins` | `INT` | -1024 ～ 1024 |
| 必填 | `line_spacing` | `INT` | -1024 ～ 1024 |
| 必填 | `position_x` | `INT` | -4096 ～ 4096 |
| 必填 | `position_y` | `INT` | -4096 ～ 4096 |
| 必填 | `rotation_angle` | `FLOAT` | -360.0 ～ 360.0 |
| 必填 | `rotation_options` | `COMBO` | 下拉选项 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-143"></a>

### 🔤️ CR Mask Text

工作流标识 `CR Mask Text`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Mask Text"]
    A["image · IMAGE<br/>text · STRING<br/>font_name · COMBO<br/>font_size · INT<br/>另有 9 项"] -->|必填| N
    B["bg_color_hex · STRING"] -->|可选| N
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
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `justify` | `COMBO` | 下拉选项 |
| 必填 | `margins` | `INT` | -1024 ～ 1024 |
| 必填 | `line_spacing` | `INT` | -1024 ～ 1024 |
| 必填 | `position_x` | `INT` | -4096 ～ 4096 |
| 必填 | `position_y` | `INT` | -4096 ～ 4096 |
| 必填 | `rotation_angle` | `FLOAT` | -360.0 ～ 360.0 |
| 必填 | `rotation_options` | `COMBO` | 下拉选项 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-144"></a>

### 🔤️ CR Select Font

工作流标识 `CR Select Font`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Select Font"]
    A["font_name · COMBO"] -->|必填| N
    N -->|输出| Z["font_name · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 输出 1 | `font_name` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-145"></a>

### 🔤️ CR Simple Text Watermark

工作流标识 `CR Simple Text Watermark`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🔤 Text`

```mermaid
flowchart LR
    N["CR Simple Text Watermark"]
    A["image · IMAGE<br/>text · STRING<br/>align · COMBO<br/>opacity · FLOAT<br/>另有 5 项"] -->|必填| N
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
| 必填 | `align` | `COMBO` | 下拉选项 |
| 必填 | `opacity` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `font_name` | `COMBO` | 下拉选项 |
| 必填 | `font_size` | `INT` | 1 ～ 1024 |
| 必填 | `font_color` | `COMBO` | 下拉选项 |
| 必填 | `x_margin` | `INT` | -1024 ～ 1024 |
| 必填 | `y_margin` | `INT` | -1024 ～ 1024 |
| 可选 | `font_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-146"></a>

### 🔵 CR Random Shape Pattern

工作流标识 `CR Random Shape Pattern`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

```mermaid
flowchart LR
    N["CR Random Shape Pattern"]
    A["width · INT<br/>height · INT<br/>num_rows · INT<br/>num_cols · INT<br/>另有 2 项"] -->|必填| N
    B["color1_hex · STRING<br/>color2_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `num_rows` | `INT` | 1 ～ 128 |
| 必填 | `num_cols` | `INT` | 1 ～ 128 |
| 必填 | `color1` | `COMBO` | 下拉选项 |
| 必填 | `color2` | `COMBO` | 下拉选项 |
| 可选 | `color1_hex` | `STRING` | 文本 |
| 可选 | `color2_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-147"></a>

### 🟡 CR Draw Shape

工作流标识 `CR Draw Shape`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

```mermaid
flowchart LR
    N["CR Draw Shape"]
    A["width · INT<br/>height · INT<br/>shape · COMBO<br/>shape_color · COMBO<br/>另有 5 项"] -->|必填| N
    B["shape_color_hex · STRING<br/>bg_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `shape` | `COMBO` | 下拉选项 |
| 必填 | `shape_color` | `COMBO` | 下拉选项 |
| 必填 | `back_color` | `COMBO` | 下拉选项 |
| 必填 | `x_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `y_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `zoom` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `rotation` | `FLOAT` | 0.0 ～ 3600.0 |
| 可选 | `shape_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-148"></a>

### 🟢 CR Draw Pie

工作流标识 `CR Draw Pie`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🟣 Shape`

```mermaid
flowchart LR
    N["CR Draw Pie"]
    A["width · INT<br/>height · INT<br/>pie_start · FLOAT<br/>pie_stop · FLOAT<br/>另有 6 项"] -->|必填| N
    B["shape_color_hex · STRING<br/>bg_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `pie_start` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `pie_stop` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `shape_color` | `COMBO` | 下拉选项 |
| 必填 | `back_color` | `COMBO` | 下拉选项 |
| 必填 | `x_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `y_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `zoom` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `rotation` | `FLOAT` | 0.0 ～ 3600.0 |
| 可选 | `shape_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-149"></a>

### ⚙️ CR Clamp Value

工作流标识 `CR Clamp Value`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Clamp Value"]
    A["a · FLOAT<br/>range_min · FLOAT<br/>range_max · FLOAT"] -->|必填| N
    N -->|输出| Z["a · FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `range_min` | `FLOAT` | 浮点数 |
| 必填 | `range_max` | `FLOAT` | 浮点数 |
| 输出 1 | `a` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-150"></a>

### ⚙️ CR Get Parameter From Prompt

工作流标识 `CR Get Parameter From Prompt`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Get Parameter From Prompt"]
    A["prompt · STRING<br/>search_string · STRING"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>text · *<br/>float · FLOAT<br/>boolean · BOOLEAN<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 接线输入 |
| 必填 | `search_string` | `STRING` | 文本 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `text` | `*` | 通配类型 |
| 输出 3 | `float` | `FLOAT` | 浮点数 |
| 输出 4 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 5 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-14.md)　·　[下一页](ports-16.md)
