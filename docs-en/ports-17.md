# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-16.md) · [Next](ports-18.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎲 CR Random RGB Gradient](#node-161) | `CR Random RGB Gradient` | 2 / 0 | `STRING` |
| [⚙️ CR Set Switch From String](#node-162) | `CR Set Switch From String` | 1 / 4 | `INT` · `STRING` |
| [⚙️ CR Set Value On Binary](#node-163) | `CR Set Value On Binary` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value On Boolean](#node-164) | `CR Set Value On Boolean` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value on String](#node-165) | `CR Set Value on String` | 1 / 3 | `*` · `BOOLEAN` · `STRING` |
| [🔀 CR Clip Input Switch](#node-166) | `CR Clip Input Switch` | 1 / 2 | `CLIP` · `STRING` |
| [🔀 CR Conditioning Input Switch](#node-167) | `CR Conditioning Input Switch` | 1 / 2 | `CONDITIONING` · `STRING` |
| [🔀 CR ControlNet Input Switch](#node-168) | `CR ControlNet Input Switch` | 3 / 2 | `CONTROL_NET` · `STRING` |
| [🔀 CR Image Input Switch](#node-169) | `CR Image Input Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔀 CR Image Input Switch (4 way)](#node-170) | `CR Image Input Switch (4 way)` | 1 / 4 | `IMAGE` · `STRING` |

<a name="node-161"></a>

### 🎲 CR Random RGB Gradient

Workflow ID `CR Random RGB Gradient` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

![🎲 CR Random RGB Gradient · wiring diagram](../docs-cn/art/node-161.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Required | `rows` | `INT` | 1 to 2048 |
| Output 1 | `multiline_text` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-162"></a>

### ⚙️ CR Set Switch From String

Workflow ID `CR Set Switch From String` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

![⚙️ CR Set Switch From String · wiring diagram](../docs-cn/art/node-162.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Optional | `switch_1` | `STRING` | Text |
| Optional | `switch_2` | `STRING` | Text |
| Optional | `switch_3` | `STRING` | Text |
| Optional | `switch_4` | `STRING` | Text |
| Output 1 | `switch` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-163"></a>

### ⚙️ CR Set Value On Binary

Workflow ID `CR Set Value On Binary` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

![⚙️ CR Set Value On Binary · wiring diagram](../docs-cn/art/node-163.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `binary` | `INT` | Connected input |
| Required | `value_if_1` | `FLOAT` | Float |
| Required | `value_if_0` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-164"></a>

### ⚙️ CR Set Value On Boolean

Workflow ID `CR Set Value On Boolean` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

![⚙️ CR Set Value On Boolean · wiring diagram](../docs-cn/art/node-164.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Connected input |
| Required | `value_if_true` | `FLOAT` | Float |
| Required | `value_if_false` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-165"></a>

### ⚙️ CR Set Value on String

Workflow ID `CR Set Value on String` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

![⚙️ CR Set Value on String · wiring diagram](../docs-cn/art/node-165.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Optional | `test_string` | `STRING` | Text |
| Optional | `value_if_true` | `STRING` | Text |
| Optional | `value_if_false` | `STRING` | Text |
| Output 1 | `STRING` | `*` | Wildcard |
| Output 2 | `BOOLEAN` | `BOOLEAN` | Boolean |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-166"></a>

### 🔀 CR Clip Input Switch

Workflow ID `CR Clip Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Clip Input Switch · wiring diagram](../docs-cn/art/node-166.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `clip1` | `CLIP` | Text encoder |
| Optional | `clip2` | `CLIP` | Text encoder |
| Output 1 | `CLIP` | `CLIP` | Text encoder |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-167"></a>

### 🔀 CR Conditioning Input Switch

Workflow ID `CR Conditioning Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Conditioning Input Switch · wiring diagram](../docs-cn/art/node-167.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `conditioning1` | `CONDITIONING` | Conditioning |
| Optional | `conditioning2` | `CONDITIONING` | Conditioning |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-168"></a>

### 🔀 CR ControlNet Input Switch

Workflow ID `CR ControlNet Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR ControlNet Input Switch · wiring diagram](../docs-cn/art/node-168.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Required | `control_net1` | `CONTROL_NET` | ControlNet |
| Required | `control_net2` | `CONTROL_NET` | ControlNet |
| Optional | `control_net1` | `CONTROL_NET` | ControlNet |
| Optional | `control_net2` | `CONTROL_NET` | ControlNet |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-169"></a>

### 🔀 CR Image Input Switch

Workflow ID `CR Image Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Image Input Switch · wiring diagram](../docs-cn/art/node-169.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `image2` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-170"></a>

### 🔀 CR Image Input Switch (4 way)

Workflow ID `CR Image Input Switch (4 way)` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Image Input Switch (4 way) · wiring diagram](../docs-cn/art/node-170.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 4 |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `image2` | `IMAGE` | Image batch |
| Optional | `image3` | `IMAGE` | Image batch |
| Optional | `image4` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-16.md) · [Next](ports-18.md)
