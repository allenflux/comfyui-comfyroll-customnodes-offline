# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Binary To Bit List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Binary To Bit List · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `bit_string` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-32"></a>

### 📜 CR Float Range List

Workflow ID `CR Float Range List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Float Range List · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start` | `FLOAT` | -99999.99 to 99999.99 |
| Required | `end` | `FLOAT` | -99999.99 to 99999.99 |
| Required | `step` | `FLOAT` | -99999.99 to 99999.99 |
| Required | `operation` | `COMBO` | `none` / `sin` / `cos` / `tan` |
| Required | `decimal_places` | `INT` | 0 to 10 |
| Required | `ignore_first_value` | `BOOLEAN` | Boolean |
| Required | `max_values_per_loop` | `INT` | 1 to 99999 |
| Required | `loops` | `INT` | 1 to 999 |
| Required | `ping_pong` | `BOOLEAN` | Boolean |
| Output 1 | `FLOAT` | `FLOAT` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-33"></a>

### 📜 CR Integer Range List

Workflow ID `CR Integer Range List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Integer Range List · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start` | `INT` | -99999 to 99999 |
| Required | `end` | `INT` | -99999 to 99999 |
| Required | `step` | `INT` | 1 to 99999 |
| Required | `loops` | `INT` | 1 to 999 |
| Required | `ping_pong` | `BOOLEAN` | Boolean |
| Output 1 | `INT` | `INT` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-34"></a>

### 📜 CR Load Text List

Workflow ID `CR Load Text List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Load Text List · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Required | `file_extension` | `COMBO` | Dropdown |
| Output 1 | `STRING` | `STRING` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-35"></a>

### 📜 CR Prompt List

Workflow ID `CR Prompt List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Prompt List · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prepend_text` | `STRING` | Text |
| Required | `multiline_text` | `STRING` | Text |
| Required | `append_text` | `STRING` | Text |
| Required | `start_index` | `INT` | 0 to 9999 |
| Required | `max_rows` | `INT` | 1 to 9999 |
| Output 1 | `prompt` | `STRING` | List |
| Output 2 | `body_text` | `STRING` | List |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-36"></a>

### 📜 CR Simple List

Workflow ID `CR Simple List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Simple List · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `list_values` | `STRING` | Text |
| Output 1 | `LIST` | `*` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-37"></a>

### 📜 CR Text Cycler

Workflow ID `CR Text Cycler` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Text Cycler · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `repeats` | `INT` | 1 to 99999 |
| Required | `loops` | `INT` | 1 to 99999 |
| Output 1 | `STRING` | `*` | List |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-38"></a>

### 📜 CR Text List

Workflow ID `CR Text List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Text List · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `multiline_text` | `STRING` | Text |
| Required | `start_index` | `INT` | 0 to 9999 |
| Required | `max_rows` | `INT` | 1 to 9999 |
| Output 1 | `STRING` | `STRING` | List |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-39"></a>

### 📜 CR Value Cycler

Workflow ID `CR Value Cycler` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List`

![📜 CR Value Cycler · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `values` | `STRING` | Text |
| Required | `repeats` | `INT` | 1 to 99999 |
| Required | `loops` | `INT` | 1 to 99999 |
| Output 1 | `FLOAT` | `FLOAT` | List |
| Output 2 | `INT` | `INT` | List |
| Output 3 | `show_text` | `STRING` | Text |

<a name="node-40"></a>

### ⌨️ CR Font File List

Workflow ID `CR Font File List` · Menu `🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO`

![⌨️ CR Font File List · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source_folder` | `COMBO` | Dropdown |
| Required | `start_index` | `INT` | 0 to 9999 |
| Required | `max_rows` | `INT` | 1 to 9999 |
| Optional | `folder_path` | `STRING` | Text |
| Output 1 | `LIST` | `*` | List |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
