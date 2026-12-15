# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-10.md) · [Next](ports-12.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📝 CR Encode Scheduled Prompts](#node-101) | `CR Encode Scheduled Prompts` | 4 / 0 | `CONDITIONING` · `STRING` |
| [📝 CR Keyframe List](#node-102) | `CR Keyframe List` | 2 / 0 | `STRING` |
| [🔢 CR Gradient Float](#node-103) | `CR Gradient Float` | 6 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Gradient Integer](#node-104) | `CR Gradient Integer` | 6 / 0 | `INT` · `STRING` |
| [🔢 CR Increment Float](#node-105) | `CR Increment Float` | 5 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Increment Integer](#node-106) | `CR Increment Integer` | 5 / 0 | `INT` · `STRING` |
| [🔢 CR Interpolate Latents](#node-107) | `CR Interpolate Latents` | 4 / 0 | `LATENT` · `STRING` |
| [🛠️ CR Current Frame](#node-108) | `CR Current Frame` | 2 / 0 | `INT` |
| [🛠️ CR Debatch Frames](#node-109) | `CR Debatch Frames` | 1 / 0 | `IMAGE` |
| [🌁 CR Color Panel](#node-110) | `CR Color Panel` | 3 / 1 | `IMAGE` · `STRING` |

<a name="node-101"></a>

### 📝 CR Encode Scheduled Prompts

Workflow ID `CR Encode Scheduled Prompts` · Menu `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

![📝 CR Encode Scheduled Prompts · wiring diagram](../docs-cn/art/node-101.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `current_prompt` | `STRING` | Text |
| Required | `next_prompt` | `STRING` | Text |
| Required | `weight` | `FLOAT` | -9999.0 to 9999.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-102"></a>

### 📝 CR Keyframe List

Workflow ID `CR Keyframe List` · Menu `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

![📝 CR Keyframe List · wiring diagram](../docs-cn/art/node-102.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `keyframe_list` | `STRING` | Text |
| Required | `keyframe_format` | `COMBO` | Dropdown |
| Output 1 | `keyframe_list` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-103"></a>

### 🔢 CR Gradient Float

Workflow ID `CR Gradient Float` · Menu `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Gradient Float · wiring diagram](../docs-cn/art/node-103.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_value` | `FLOAT` | 0.0 to 9999.0 |
| Required | `end_value` | `FLOAT` | 0.0 to 9999.0 |
| Required | `start_frame` | `INT` | 0.0 to 9999.0 |
| Required | `frame_duration` | `INT` | 0.0 to 9999.0 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `gradient_profile` | `COMBO` | Dropdown |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-104"></a>

### 🔢 CR Gradient Integer

Workflow ID `CR Gradient Integer` · Menu `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Gradient Integer · wiring diagram](../docs-cn/art/node-104.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_value` | `INT` | 0.0 to 9999.0 |
| Required | `end_value` | `INT` | 0.0 to 9999.0 |
| Required | `start_frame` | `INT` | 0.0 to 9999.0 |
| Required | `frame_duration` | `INT` | 0.0 to 9999.0 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `gradient_profile` | `COMBO` | Dropdown |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-105"></a>

### 🔢 CR Increment Float

Workflow ID `CR Increment Float` · Menu `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Increment Float · wiring diagram](../docs-cn/art/node-105.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_value` | `FLOAT` | 0.0 to 9999.0 |
| Required | `step` | `FLOAT` | -9999.0 to 9999.0 |
| Required | `start_frame` | `INT` | 0.0 to 9999.0 |
| Required | `frame_duration` | `INT` | 0.0 to 9999.0 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-106"></a>

### 🔢 CR Increment Integer

Workflow ID `CR Increment Integer` · Menu `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Increment Integer · wiring diagram](../docs-cn/art/node-106.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_value` | `INT` | 0.0 to 9999.0 |
| Required | `step` | `INT` | -9999.0 to 9999.0 |
| Required | `start_frame` | `INT` | 0.0 to 9999.0 |
| Required | `frame_duration` | `INT` | 0.0 to 9999.0 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-107"></a>

### 🔢 CR Interpolate Latents

Workflow ID `CR Interpolate Latents` · Menu `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Interpolate Latents · wiring diagram](../docs-cn/art/node-107.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent1` | `LATENT` | Latent samples |
| Required | `latent2` | `LATENT` | Latent samples |
| Required | `weight` | `FLOAT` | 0.0 to 1.0 |
| Required | `method` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-108"></a>

### 🛠️ CR Current Frame

Workflow ID `CR Current Frame` · Menu `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

![🛠️ CR Current Frame · wiring diagram](../docs-cn/art/node-108.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | -10000 to 10000 |
| Required | `print_to_console` | `COMBO` | Dropdown |
| Output 1 | `index` | `INT` | Integer |

<a name="node-109"></a>

### 🛠️ CR Debatch Frames

Workflow ID `CR Debatch Frames` · Menu `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

![🛠️ CR Debatch Frames · wiring diagram](../docs-cn/art/node-109.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `frames` | `IMAGE` | Image batch |
| Output 1 | `debatched_frames` | `IMAGE` | List |

<a name="node-110"></a>

### 🌁 CR Color Panel

Workflow ID `CR Color Panel` · Menu `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Color Panel · wiring diagram](../docs-cn/art/node-110.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `panel_width` | `INT` | 8 to 4096 |
| Required | `panel_height` | `INT` | 8 to 4096 |
| Required | `fill_color` | `COMBO` | Dropdown |
| Optional | `fill_color_hex` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-10.md) · [Next](ports-12.md)
