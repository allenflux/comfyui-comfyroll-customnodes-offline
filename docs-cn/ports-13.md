# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-12.md)　·　[下一页](ports-14.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Simple Binary Pattern`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Simple Binary Pattern"]
    A["binary_pattern · STRING<br/>width · INT<br/>height · INT"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `binary_pattern` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-122"></a>

### 🟦 CR Checker Pattern

工作流标识 `CR Checker Pattern`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Checker Pattern"]
    A["mode · COMBO<br/>width · INT<br/>height · INT<br/>color_1 · COMBO<br/>另有 3 项"] -->|必填| N
    B["color1_hex · STRING<br/>color2_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `regular` / `stepped` |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `color_1` | `COMBO` | 下拉选项 |
| 必填 | `color_2` | `COMBO` | 下拉选项 |
| 必填 | `grid_frequency` | `INT` | 1 ～ 200 |
| 必填 | `step` | `INT` | 2 ～ 200 |
| 可选 | `color1_hex` | `STRING` | 文本 |
| 可选 | `color2_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-123"></a>

### 🟧 CR Starburst Colors

工作流标识 `CR Starburst Colors`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Starburst Colors"]
    A["width · INT<br/>height · INT<br/>num_triangles · INT<br/>color_1 · COMBO<br/>另有 5 项"] -->|必填| N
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
| 必填 | `num_triangles` | `INT` | 1 ～ 512 |
| 必填 | `color_1` | `COMBO` | 下拉选项 |
| 必填 | `color_2` | `COMBO` | 下拉选项 |
| 必填 | `center_x` | `INT` | 0 ～ 512 |
| 必填 | `center_y` | `INT` | 0 ～ 512 |
| 必填 | `rotation` | `FLOAT` | 0 ～ 720 |
| 必填 | `bbox_factor` | `FLOAT` | 0 ～ 2 |
| 可选 | `color1_hex` | `STRING` | 文本 |
| 可选 | `color2_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-124"></a>

### 🟧 CR Starburst Lines

工作流标识 `CR Starburst Lines`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Starburst Lines"]
    A["width · INT<br/>height · INT<br/>num_lines · INT<br/>line_length · FLOAT<br/>另有 6 项"] -->|必填| N
    B["line_color_hex · STRING<br/>bg_color_hex · STRING"] -->|可选| N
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
| 必填 | `num_lines` | `INT` | 1 ～ 500 |
| 必填 | `line_length` | `FLOAT` | 0 ～ 100 |
| 必填 | `line_width` | `INT` | 1 ～ 512 |
| 必填 | `line_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `center_x` | `INT` | 0 ～ 1024 |
| 必填 | `center_y` | `INT` | 0 ～ 1024 |
| 必填 | `rotation` | `FLOAT` | 0 ～ 720 |
| 可选 | `line_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-125"></a>

### 🟨 CR Color Gradient

工作流标识 `CR Color Gradient`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Color Gradient"]
    A["width · INT<br/>height · INT<br/>start_color · COMBO<br/>end_color · COMBO<br/>另有 3 项"] -->|必填| N
    B["start_color_hex · STRING<br/>end_color_hex · STRING"] -->|可选| N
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
| 必填 | `start_color` | `COMBO` | 下拉选项 |
| 必填 | `end_color` | `COMBO` | 下拉选项 |
| 必填 | `gradient_distance` | `FLOAT` | 0 ～ 2 |
| 必填 | `linear_transition` | `FLOAT` | 0 ～ 1 |
| 必填 | `orientation` | `COMBO` | 下拉选项 |
| 可选 | `start_color_hex` | `STRING` | 文本 |
| 可选 | `end_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-126"></a>

### 🟨 CR Radial Gradient

工作流标识 `CR Radial Gradient`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Radial Gradient"]
    A["width · INT<br/>height · INT<br/>start_color · COMBO<br/>end_color · COMBO<br/>另有 3 项"] -->|必填| N
    B["start_color_hex · STRING<br/>end_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_Help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `start_color` | `COMBO` | 下拉选项 |
| 必填 | `end_color` | `COMBO` | 下拉选项 |
| 必填 | `gradient_distance` | `FLOAT` | 0 ～ 2 |
| 必填 | `radial_center_x` | `FLOAT` | 0 ～ 1 |
| 必填 | `radial_center_y` | `FLOAT` | 0 ～ 1 |
| 可选 | `start_color_hex` | `STRING` | 文本 |
| 可选 | `end_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_Help` | `STRING` | 文本 |

<a name="node-127"></a>

### 🟩 CR Polygons

工作流标识 `CR Polygons`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Polygons"]
    A["mode · COMBO<br/>width · INT<br/>height · INT<br/>rows · INT<br/>另有 5 项"] -->|必填| N
    B["face_color_hex · STRING<br/>bg_color_hex · STRING<br/>line_color_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `hexagons` / `triangles` |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `rows` | `INT` | 1 ～ 512 |
| 必填 | `columns` | `INT` | 1 ～ 512 |
| 必填 | `face_color` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `line_color` | `COMBO` | 下拉选项 |
| 必填 | `line_width` | `INT` | 0 ～ 512 |
| 可选 | `face_color_hex` | `STRING` | 文本 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 可选 | `line_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-128"></a>

### 🟪 CR Style Bars

工作流标识 `CR Style Bars`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Style Bars"]
    A["mode · COMBO<br/>width · INT<br/>height · INT<br/>bar_style · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `color bars` / `sin wave` / `gradient bars` |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `bar_style` | `COMBO` | 下拉选项 |
| 必填 | `orientation` | `COMBO` | 下拉选项 |
| 必填 | `bar_frequency` | `INT` | 1 ～ 200 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-129"></a>

### 🟫 CR Color Bars

工作流标识 `CR Color Bars`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Color Bars"]
    A["mode · COMBO<br/>width · INT<br/>height · INT<br/>color_1 · COMBO<br/>另有 4 项"] -->|必填| N
    B["color1_hex · STRING<br/>color2_hex · STRING"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `color_1` | `COMBO` | 下拉选项 |
| 必填 | `color_2` | `COMBO` | 下拉选项 |
| 必填 | `orientation` | `COMBO` | 下拉选项 |
| 必填 | `bar_frequency` | `INT` | 1 ～ 200 |
| 必填 | `offset` | `FLOAT` | 0 ～ 20 |
| 可选 | `color1_hex` | `STRING` | 文本 |
| 可选 | `color2_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-130"></a>

### 🟫 CR Halftone Grid

工作流标识 `CR Halftone Grid`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern`

```mermaid
flowchart LR
    N["CR Halftone Grid"]
    A["width · INT<br/>height · INT<br/>dot_style · COMBO<br/>reverse_dot_style · COMBO<br/>另有 4 项"] -->|必填| N
    B["bg_color_hex · STRING"] -->|可选| N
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
| 必填 | `dot_style` | `COMBO` | 下拉选项 |
| 必填 | `reverse_dot_style` | `COMBO` | 下拉选项 |
| 必填 | `dot_frequency` | `INT` | 1 ～ 200 |
| 必填 | `background_color` | `COMBO` | 下拉选项 |
| 必填 | `x_pos` | `FLOAT` | 0 ～ 1 |
| 必填 | `y_pos` | `FLOAT` | 0 ～ 1 |
| 可选 | `bg_color_hex` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-12.md)　·　[下一页](ports-14.md)
