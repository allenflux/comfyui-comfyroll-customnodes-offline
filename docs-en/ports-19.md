# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-18.md) · [Next](ports-20.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Index Increment` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Index Increment · wiring diagram](../docs-cn/art/node-181.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | Connected input |
| Required | `interval` | `INT` | -10000 to 10000 |
| Output 1 | `index` | `INT` | Integer |
| Output 2 | `interval` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-182"></a>

### 🔢 CR Index Multiply

Workflow ID `CR Index Multiply` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Index Multiply · wiring diagram](../docs-cn/art/node-182.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | Connected input |
| Required | `factor` | `INT` | 0 to 10000 |
| Output 1 | `index` | `INT` | Integer |
| Output 2 | `factor` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-183"></a>

### 🔢 CR Index Reset

Workflow ID `CR Index Reset` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Index Reset · wiring diagram](../docs-cn/art/node-183.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | Connected input |
| Required | `reset_to` | `INT` | 0 to 10000 |
| Output 1 | `index` | `INT` | Integer |
| Output 2 | `reset_to` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-184"></a>

### 🔢 CR Trigger

Workflow ID `CR Trigger` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Trigger · wiring diagram](../docs-cn/art/node-184.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | 0.0 to 9999.0 |
| Required | `trigger_value` | `INT` | 0 to 10000 |
| Output 1 | `index` | `INT` | Integer |
| Output 2 | `trigger` | `BOOLEAN` | Boolean |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-185"></a>

### 🔤 CR Multiline Text

Workflow ID `CR Multiline Text` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Multiline Text · wiring diagram](../docs-cn/art/node-185.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `convert_from_csv` | `BOOLEAN` | Boolean |
| Required | `csv_quote_char` | `STRING` | Text |
| Required | `remove_chars` | `BOOLEAN` | Boolean |
| Required | `chars_to_remove` | `STRING` | Text |
| Required | `split_string` | `BOOLEAN` | Boolean |
| Output 1 | `multiline_text` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-186"></a>

### 🔤 CR Save Text To File

Workflow ID `CR Save Text To File` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Save Text To File · wiring diagram](../docs-cn/art/node-186.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `multiline_text` | `STRING` | Text |
| Required | `output_file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Required | `file_extension` | `COMBO` | Dropdown |
| Output 1 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-187"></a>

### 🔤 CR Split String

Workflow ID `CR Split String` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Split String · wiring diagram](../docs-cn/art/node-187.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Optional | `delimiter` | `STRING` | Text |
| Output 1 | `string_1` | `*` | Wildcard |
| Output 2 | `string_2` | `*` | Wildcard |
| Output 3 | `string_3` | `*` | Wildcard |
| Output 4 | `string_4` | `*` | Wildcard |
| Output 5 | `show_help` | `STRING` | Text |

<a name="node-188"></a>

### 🔤 CR Text

Workflow ID `CR Text` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Text · wiring diagram](../docs-cn/art/node-188.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `text` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-189"></a>

### 🔤 CR Text Concatenate

Workflow ID `CR Text Concatenate` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Text Concatenate · wiring diagram](../docs-cn/art/node-189.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `text1` | `STRING` | Connected input |
| Optional | `text2` | `STRING` | Connected input |
| Optional | `separator` | `STRING` | Text |
| Output 1 | `STRING` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-190"></a>

### 🔤 CR Text Length

Workflow ID `CR Text Length` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Text Length · wiring diagram](../docs-cn/art/node-190.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-18.md) · [Next](ports-20.md)
