# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-15.md)　·　[下一页](ports-17.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Integer Multiple`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Integer Multiple"]
    A["integer · INT<br/>multiple · FLOAT"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `integer` | `INT` | 整数 |
| 必填 | `multiple` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-152"></a>

### ⚙️ CR Math Operation

工作流标识 `CR Math Operation`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Math Operation"]
    A["a · FLOAT<br/>operation · COMBO<br/>decimal_places · INT"] -->|必填| N
    N -->|输出| Z["a · FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `operation` | `COMBO` | `sin` / `cos` / `tan` / `sqrt` / `exp` / `log` / `neg` / `abs` |
| 必填 | `decimal_places` | `INT` | 0 ～ 10 |
| 输出 1 | `a` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-153"></a>

### ⚙️ CR Select ISO Size

工作流标识 `CR Select ISO Size`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Select ISO Size"]
    A["iso_size · COMBO"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `iso_size` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-154"></a>

### ⚙️ CR Select Resize Method

工作流标识 `CR Select Resize Method`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Select Resize Method"]
    A["method · COMBO"] -->|必填| N
    N -->|输出| Z["method · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `method` | `COMBO` | `Fit` / `Crop` |
| 输出 1 | `method` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-155"></a>

### ⚙️ CR Value

工作流标识 `CR Value`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other`

```mermaid
flowchart LR
    N["CR Value"]
    A["value · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `INT` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-156"></a>

### 🎲 CR Random Hex Color

工作流标识 `CR Random Hex Color`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random Hex Color"]
    A["seed · INT"] -->|必填| N
    N -->|输出| Z["hex_color1 · STRING<br/>hex_color2 · STRING<br/>hex_color3 · STRING<br/>hex_color4 · STRING<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `hex_color1` | `STRING` | 文本 |
| 输出 2 | `hex_color2` | `STRING` | 文本 |
| 输出 3 | `hex_color3` | `STRING` | 文本 |
| 输出 4 | `hex_color4` | `STRING` | 文本 |
| 输出 5 | `show_help` | `STRING` | 文本 |

<a name="node-157"></a>

### 🎲 CR Random Multiline Colors

工作流标识 `CR Random Multiline Colors`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random Multiline Colors"]
    A["seed · INT<br/>value_type · COMBO<br/>rows · INT"] -->|必填| N
    N -->|输出| Z["multiline_text · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `value_type` | `COMBO` | 下拉选项 |
| 必填 | `rows` | `INT` | 1 ～ 2048 |
| 输出 1 | `multiline_text` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-158"></a>

### 🎲 CR Random Multiline Values

工作流标识 `CR Random Multiline Values`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random Multiline Values"]
    A["seed · INT<br/>value_type · COMBO<br/>rows · INT<br/>string_length · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["multiline_text · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `value_type` | `COMBO` | 下拉选项 |
| 必填 | `rows` | `INT` | 1 ～ 2048 |
| 必填 | `string_length` | `INT` | 1 ～ 1024 |
| 必填 | `custom_values` | `STRING` | 文本 |
| 必填 | `prepend_text` | `STRING` | 文本 |
| 输出 1 | `multiline_text` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-159"></a>

### 🎲 CR Random Panel Codes

工作流标识 `CR Random Panel Codes`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random Panel Codes"]
    A["seed · INT<br/>rows · INT<br/>string_length · INT<br/>values · STRING"] -->|必填| N
    N -->|输出| Z["multiline_text · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `rows` | `INT` | 1 ～ 2048 |
| 必填 | `string_length` | `INT` | 1 ～ 1024 |
| 必填 | `values` | `STRING` | 文本 |
| 输出 1 | `multiline_text` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-160"></a>

### 🎲 CR Random RGB

工作流标识 `CR Random RGB`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random RGB"]
    A["seed · INT"] -->|必填| N
    N -->|输出| Z["rgb_1 · STRING<br/>rgb_2 · STRING<br/>rgb_3 · STRING<br/>rgb_4 · STRING<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `rgb_1` | `STRING` | 文本 |
| 输出 2 | `rgb_2` | `STRING` | 文本 |
| 输出 3 | `rgb_3` | `STRING` | 文本 |
| 输出 4 | `rgb_4` | `STRING` | 文本 |
| 输出 5 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-15.md)　·　[下一页](ports-17.md)
