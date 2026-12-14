# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-19.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🔤 CR Text Operation](#node-191) | `CR Text Operation` | 2 / 0 | `*` · `STRING` |
| [🔤 CR Text Replace](#node-192) | `CR Text Replace` | 1 / 6 | `*` · `STRING` |
| [🔤 Text Blacklist](#node-193) | `CR Text Blacklist` | 2 / 1 | `*` · `STRING` |
| [🔧 CR Float To Integer](#node-194) | `CR Float To Integer` | 1 / 0 | `INT` · `STRING` |
| [🔧 CR Float To String](#node-195) | `CR Float To String` | 1 / 0 | `STRING` |
| [🔧 CR Integer To String](#node-196) | `CR Integer To String` | 1 / 0 | `STRING` |
| [🔧 CR String To Boolean](#node-197) | `CR String To Boolean` | 1 / 0 | `BOOLEAN` · `STRING` |
| [🔧 CR String To Combo](#node-198) | `CR String To Combo` | 1 / 0 | `*` · `STRING` |
| [🔧 CR String To Number](#node-199) | `CR String To Number` | 2 / 0 | `INT` · `FLOAT` · `STRING` |

<a name="node-191"></a>

### 🔤 CR Text Operation

工作流标识 `CR Text Operation`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Text Operation"]
    A["text · STRING<br/>operation · COMBO"] -->|必填| N
    N -->|输出| Z["STRING · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 必填 | `operation` | `COMBO` | `uppercase` / `lowercase` / `capitalize` / `invert_case` / `reverse` / `trim` / `remove_spaces` |
| 输出 1 | `STRING` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-192"></a>

### 🔤 CR Text Replace

工作流标识 `CR Text Replace`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Text Replace"]
    A["text · STRING"] -->|必填| N
    B["find1 · STRING<br/>replace1 · STRING<br/>find2 · STRING<br/>replace2 · STRING<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["STRING · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 可选 | `find1` | `STRING` | 文本 |
| 可选 | `replace1` | `STRING` | 文本 |
| 可选 | `find2` | `STRING` | 文本 |
| 可选 | `replace2` | `STRING` | 文本 |
| 可选 | `find3` | `STRING` | 文本 |
| 可选 | `replace3` | `STRING` | 文本 |
| 输出 1 | `STRING` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-193"></a>

### 🔤 Text Blacklist

工作流标识 `CR Text Blacklist`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["Text Blacklist"]
    A["text · STRING<br/>blacklist_words · STRING"] -->|必填| N
    B["replacement_text · STRING"] -->|可选| N
    N -->|输出| Z["STRING · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 必填 | `blacklist_words` | `STRING` | 文本 |
| 可选 | `replacement_text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-194"></a>

### 🔧 CR Float To Integer

工作流标识 `CR Float To Integer`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR Float To Integer"]
    A["_float · FLOAT"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `_float` | `FLOAT` | 接线输入 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-195"></a>

### 🔧 CR Float To String

工作流标识 `CR Float To String`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR Float To String"]
    A["float_ · FLOAT"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float_` | `FLOAT` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-196"></a>

### 🔧 CR Integer To String

工作流标识 `CR Integer To String`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR Integer To String"]
    A["int_ · INT"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int_` | `INT` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-197"></a>

### 🔧 CR String To Boolean

工作流标识 `CR String To Boolean`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR String To Boolean"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["BOOLEAN<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-198"></a>

### 🔧 CR String To Combo

工作流标识 `CR String To Combo`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR String To Combo"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["any · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 输出 1 | `any` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-199"></a>

### 🔧 CR String To Number

工作流标识 `CR String To Number`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

```mermaid
flowchart LR
    N["CR String To Number"]
    A["text · STRING<br/>round_integer · COMBO"] -->|必填| N
    N -->|输出| Z["INT<br/>FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 必填 | `round_integer` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-19.md)
