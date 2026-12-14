# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [📜 CR Binary To Bit List](#node-31) | `CR Binary To Bit List` | 1 / 0 | `STRING` |
| [📜 CR Float Range List](#node-32) | `CR Float Range List` | 9 / 0 | `FLOAT` · `STRING` |
| [📜 CR Integer Range List](#node-33) | `CR Integer Range List` | 5 / 0 | `INT` · `STRING` |
| [📜 CR Load Text List](#node-34) | `CR Load Text List` | 3 / 0 | `STRING` |
| [📜 CR Prompt List](#node-35) | `CR Prompt List` | 5 / 0 | `STRING` |
| [📜 CR Simple List](#node-36) | `CR Simple List` | 1 / 0 | `*` · `STRING` |
| [📜 CR Text Cycler](#node-37) | `CR Text Cycler` | 3 / 0 | `*` · `STRING` |
| [📜 CR Text List](#node-38) | `CR Text List` | 3 / 0 | `STRING` |
| [📜 CR Value Cycler](#node-39) | `CR Value Cycler` | 3 / 0 | `FLOAT` · `INT` · `STRING` |
| [⌨️ CR Font File List](#node-40) | `CR Font File List` | 3 / 1 | `*` · `STRING` |

<a name="node-31"></a>

### 📜 CR Binary To Bit List

工作流标识 `CR Binary To Bit List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Binary To Bit List"]
    A["bit_string · STRING"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bit_string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-32"></a>

### 📜 CR Float Range List

工作流标识 `CR Float Range List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Float Range List"]
    A["start · FLOAT<br/>end · FLOAT<br/>step · FLOAT<br/>operation · COMBO<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start` | `FLOAT` | -99999.99 ～ 99999.99 |
| 必填 | `end` | `FLOAT` | -99999.99 ～ 99999.99 |
| 必填 | `step` | `FLOAT` | -99999.99 ～ 99999.99 |
| 必填 | `operation` | `COMBO` | `none` / `sin` / `cos` / `tan` |
| 必填 | `decimal_places` | `INT` | 0 ～ 10 |
| 必填 | `ignore_first_value` | `BOOLEAN` | 布尔值 |
| 必填 | `max_values_per_loop` | `INT` | 1 ～ 99999 |
| 必填 | `loops` | `INT` | 1 ～ 999 |
| 必填 | `ping_pong` | `BOOLEAN` | 布尔值 |
| 输出 1 | `FLOAT` | `FLOAT` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-33"></a>

### 📜 CR Integer Range List

工作流标识 `CR Integer Range List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Integer Range List"]
    A["start · INT<br/>end · INT<br/>step · INT<br/>loops · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start` | `INT` | -99999 ～ 99999 |
| 必填 | `end` | `INT` | -99999 ～ 99999 |
| 必填 | `step` | `INT` | 1 ～ 99999 |
| 必填 | `loops` | `INT` | 1 ～ 999 |
| 必填 | `ping_pong` | `BOOLEAN` | 布尔值 |
| 输出 1 | `INT` | `INT` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-34"></a>

### 📜 CR Load Text List

工作流标识 `CR Load Text List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Load Text List"]
    A["input_file_path · STRING<br/>file_name · STRING<br/>file_extension · COMBO"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 必填 | `file_extension` | `COMBO` | 下拉选项 |
| 输出 1 | `STRING` | `STRING` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-35"></a>

### 📜 CR Prompt List

工作流标识 `CR Prompt List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Prompt List"]
    A["prepend_text · STRING<br/>multiline_text · STRING<br/>append_text · STRING<br/>start_index · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>body_text · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prepend_text` | `STRING` | 文本 |
| 必填 | `multiline_text` | `STRING` | 文本 |
| 必填 | `append_text` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 0 ～ 9999 |
| 必填 | `max_rows` | `INT` | 1 ～ 9999 |
| 输出 1 | `prompt` | `STRING` | 列表 |
| 输出 2 | `body_text` | `STRING` | 列表 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-36"></a>

### 📜 CR Simple List

工作流标识 `CR Simple List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Simple List"]
    A["list_values · STRING"] -->|必填| N
    N -->|输出| Z["LIST · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `list_values` | `STRING` | 文本 |
| 输出 1 | `LIST` | `*` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-37"></a>

### 📜 CR Text Cycler

工作流标识 `CR Text Cycler`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Text Cycler"]
    A["text · STRING<br/>repeats · INT<br/>loops · INT"] -->|必填| N
    N -->|输出| Z["STRING · *<br/>show_text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `repeats` | `INT` | 1 ～ 99999 |
| 必填 | `loops` | `INT` | 1 ～ 99999 |
| 输出 1 | `STRING` | `*` | 列表 |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-38"></a>

### 📜 CR Text List

工作流标识 `CR Text List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Text List"]
    A["multiline_text · STRING<br/>start_index · INT<br/>max_rows · INT"] -->|必填| N
    N -->|输出| Z["STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `multiline_text` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 0 ～ 9999 |
| 必填 | `max_rows` | `INT` | 1 ～ 9999 |
| 输出 1 | `STRING` | `STRING` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-39"></a>

### 📜 CR Value Cycler

工作流标识 `CR Value Cycler`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List`

```mermaid
flowchart LR
    N["CR Value Cycler"]
    A["values · STRING<br/>repeats · INT<br/>loops · INT"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>INT<br/>show_text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `values` | `STRING` | 文本 |
| 必填 | `repeats` | `INT` | 1 ～ 99999 |
| 必填 | `loops` | `INT` | 1 ～ 99999 |
| 输出 1 | `FLOAT` | `FLOAT` | 列表 |
| 输出 2 | `INT` | `INT` | 列表 |
| 输出 3 | `show_text` | `STRING` | 文本 |

<a name="node-40"></a>

### ⌨️ CR Font File List

工作流标识 `CR Font File List`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

```mermaid
flowchart LR
    N["CR Font File List"]
    A["source_folder · COMBO<br/>start_index · INT<br/>max_rows · INT"] -->|必填| N
    B["folder_path · STRING"] -->|可选| N
    N -->|输出| Z["LIST · *<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source_folder` | `COMBO` | 下拉选项 |
| 必填 | `start_index` | `INT` | 0 ～ 9999 |
| 必填 | `max_rows` | `INT` | 1 ～ 9999 |
| 可选 | `folder_path` | `STRING` | 文本 |
| 输出 1 | `LIST` | `*` | 列表 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
