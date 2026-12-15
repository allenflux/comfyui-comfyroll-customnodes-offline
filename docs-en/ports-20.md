# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-19.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Text Operation` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Text Operation · wiring diagram](../docs-cn/art/node-191.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Required | `operation` | `COMBO` | `uppercase` / `lowercase` / `capitalize` / `invert_case` / `reverse` / `trim` / `remove_spaces` |
| Output 1 | `STRING` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-192"></a>

### 🔤 CR Text Replace

Workflow ID `CR Text Replace` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 CR Text Replace · wiring diagram](../docs-cn/art/node-192.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Optional | `find1` | `STRING` | Text |
| Optional | `replace1` | `STRING` | Text |
| Optional | `find2` | `STRING` | Text |
| Optional | `replace2` | `STRING` | Text |
| Optional | `find3` | `STRING` | Text |
| Optional | `replace3` | `STRING` | Text |
| Output 1 | `STRING` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-193"></a>

### 🔤 Text Blacklist

Workflow ID `CR Text Blacklist` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔤 Text`

![🔤 Text Blacklist · wiring diagram](../docs-cn/art/node-193.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Required | `blacklist_words` | `STRING` | Text |
| Optional | `replacement_text` | `STRING` | Text |
| Output 1 | `STRING` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-194"></a>

### 🔧 CR Float To Integer

Workflow ID `CR Float To Integer` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR Float To Integer · wiring diagram](../docs-cn/art/node-194.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `_float` | `FLOAT` | Connected input |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-195"></a>

### 🔧 CR Float To String

Workflow ID `CR Float To String` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR Float To String · wiring diagram](../docs-cn/art/node-195.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `float_` | `FLOAT` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-196"></a>

### 🔧 CR Integer To String

Workflow ID `CR Integer To String` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR Integer To String · wiring diagram](../docs-cn/art/node-196.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int_` | `INT` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-197"></a>

### 🔧 CR String To Boolean

Workflow ID `CR String To Boolean` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR String To Boolean · wiring diagram](../docs-cn/art/node-197.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-198"></a>

### 🔧 CR String To Combo

Workflow ID `CR String To Combo` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR String To Combo · wiring diagram](../docs-cn/art/node-198.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Output 1 | `any` | `*` | Wildcard |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-199"></a>

### 🔧 CR String To Number

Workflow ID `CR String To Number` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion`

![🔧 CR String To Number · wiring diagram](../docs-cn/art/node-199.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Required | `round_integer` | `COMBO` | Dropdown |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-19.md)
