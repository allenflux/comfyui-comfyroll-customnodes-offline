# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-18.md)　·　[下一页](ports-20.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🔢 CR Index Increment](#node-181) | `CR Index Increment` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Multiply](#node-182) | `CR Index Multiply` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Reset](#node-183) | `CR Index Reset` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Trigger](#node-184) | `CR Trigger` | 2 / 0 | `INT` · `BOOLEAN` · `STRING` |
| [🔤 CR Multiline Text](#node-185) | `CR Multiline Text` | 6 / 0 | `*` · `STRING` |
| [🔤 CR Save Text To File](#node-186) | `CR Save Text To File` | 4 / 0 | `STRING` |
| [🔤 CR Split String](#node-187) | `CR Split String` | 1 / 1 | `*` · `STRING` |
| [🔤 CR Text](#node-188) | `CR Text` | 1 / 0 | `*` · `STRING` |
| [🔤 CR Text Concatenate](#node-189) | `CR Text Concatenate` | 0 / 3 | `*` · `STRING` |
| [🔤 CR Text Length](#node-190) | `CR Text Length` | 1 / 0 | `INT` · `STRING` |

<a name="node-181"></a>

### 🔢 CR Index Increment

工作流标识 `CR Index Increment`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

```mermaid
flowchart LR
    N["CR Index Increment"]
    A["index · INT<br/>interval · INT"] -->|必填| N
    N -->|输出| Z["index · INT<br/>interval · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 接线输入 |
| 必填 | `interval` | `INT` | -10000 ～ 10000 |
| 输出 1 | `index` | `INT` | 整数 |
| 输出 2 | `interval` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-182"></a>

### 🔢 CR Index Multiply

工作流标识 `CR Index Multiply`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

```mermaid
flowchart LR
    N["CR Index Multiply"]
    A["index · INT<br/>factor · INT"] -->|必填| N
    N -->|输出| Z["index · INT<br/>factor · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 接线输入 |
| 必填 | `factor` | `INT` | 0 ～ 10000 |
| 输出 1 | `index` | `INT` | 整数 |
| 输出 2 | `factor` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-183"></a>

### 🔢 CR Index Reset

工作流标识 `CR Index Reset`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

```mermaid
flowchart LR
    N["CR Index Reset"]
    A["index · INT<br/>reset_to · INT"] -->|必填| N
    N -->|输出| Z["index · INT<br/>reset_to · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 接线输入 |
| 必填 | `reset_to` | `INT` | 0 ～ 10000 |
| 输出 1 | `index` | `INT` | 整数 |
| 输出 2 | `reset_to` | `INT` | 整数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-184"></a>

### 🔢 CR Trigger

工作流标识 `CR Trigger`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

```mermaid
flowchart LR
    N["CR Trigger"]
    A["index · INT<br/>trigger_value · INT"] -->|必填| N
    N -->|输出| Z["index · INT<br/>trigger · BOOLEAN<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `trigger_value` | `INT` | 0 ～ 10000 |
| 输出 1 | `index` | `INT` | 整数 |
| 输出 2 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-185"></a>

### 🔤 CR Multiline Text

工作流标识 `CR Multiline Text`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Multiline Text"]
    A["text · STRING<br/>convert_from_csv · BOOLEAN<br/>csv_quote_char · STRING<br/>remove_chars · BOOLEAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["multiline_text · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `convert_from_csv` | `BOOLEAN` | 布尔值 |
| 必填 | `csv_quote_char` | `STRING` | 文本 |
| 必填 | `remove_chars` | `BOOLEAN` | 布尔值 |
| 必填 | `chars_to_remove` | `STRING` | 文本 |
| 必填 | `split_string` | `BOOLEAN` | 布尔值 |
| 输出 1 | `multiline_text` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-186"></a>

### 🔤 CR Save Text To File

工作流标识 `CR Save Text To File`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Save Text To File"]
    A["multiline_text · STRING<br/>output_file_path · STRING<br/>file_name · STRING<br/>file_extension · COMBO"] -->|必填| N
    N -->|输出| Z["show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `multiline_text` | `STRING` | 文本 |
| 必填 | `output_file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 必填 | `file_extension` | `COMBO` | 下拉选项 |
| 输出 1 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-187"></a>

### 🔤 CR Split String

工作流标识 `CR Split String`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Split String"]
    A["text · STRING"] -->|必填| N
    B["delimiter · STRING"] -->|可选| N
    N -->|输出| Z["string_1 · *<br/>string_2 · *<br/>string_3 · *<br/>string_4 · *<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 可选 | `delimiter` | `STRING` | 文本 |
| 输出 1 | `string_1` | `*` | 通配类型 |
| 输出 2 | `string_2` | `*` | 通配类型 |
| 输出 3 | `string_3` | `*` | 通配类型 |
| 输出 4 | `string_4` | `*` | 通配类型 |
| 输出 5 | `show_help` | `STRING` | 文本 |

<a name="node-188"></a>

### 🔤 CR Text

工作流标识 `CR Text`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Text"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["text · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `text` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-189"></a>

### 🔤 CR Text Concatenate

工作流标识 `CR Text Concatenate`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Text Concatenate"]
    B["text1 · STRING<br/>text2 · STRING<br/>separator · STRING"] -->|可选| N
    N -->|输出| Z["STRING · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `text1` | `STRING` | 接线输入 |
| 可选 | `text2` | `STRING` | 接线输入 |
| 可选 | `separator` | `STRING` | 文本 |
| 输出 1 | `STRING` | `*` | 通配类型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-190"></a>

### 🔤 CR Text Length

工作流标识 `CR Text Length`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

```mermaid
flowchart LR
    N["CR Text Length"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-18.md)　·　[下一页](ports-20.md)
