# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⌨️ CR Output Flow Frames](#node-71) | `CR Output Flow Frames` | 4 / 2 | Output node |
| [CR Cycle Images (Legacy)](#node-72) | `CR Cycle Images` | 5 / 0 | `IMAGE` · `STRING` |
| [CR Cycle Images Simple (Legacy)](#node-73) | `CR Cycle Images Simple` | 4 / 6 | `IMAGE` · `STRING` |
| [CR Cycle LoRAs (Legacy)](#node-74) | `CR Cycle LoRAs` | 7 / 0 | `MODEL` · `CLIP` · `STRING` |
| [CR Cycle Models (Legacy)](#node-75) | `CR Cycle Models` | 7 / 0 | `MODEL` · `CLIP` · `VAE` … |
| [CR Cycle Text (Legacy)](#node-76) | `CR Cycle Text` | 5 / 0 | `STRING` |
| [CR Cycle Text Simple (Legacy)](#node-77) | `CR Cycle Text Simple` | 4 / 6 | `STRING` |
| [CR Image List (Legacy)](#node-78) | `CR Image List` | 0 / 11 | `IMAGE_LIST` · `STRING` |
| [CR Image List Simple (Legacy)](#node-79) | `CR Image List Simple` | 0 / 6 | `IMAGE_LIST_SIMPLE` · `STRING` |
| [CR LoRA List (Legacy)](#node-80) | `CR LoRA List` | 12 / 1 | `LORA_LIST` · `STRING` |

<a name="node-71"></a>

### ⌨️ CR Output Flow Frames

Workflow ID `CR Output Flow Frames` · Menu `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Output Flow Frames · wiring diagram](../docs-cn/art/node-071.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `output_folder` | `COMBO` | Dropdown |
| Required | `current_image` | `IMAGE` | Image batch |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `current_frame` | `INT` | Connected input |
| Optional | `interpolated_img` | `IMAGE` | Image batch |
| Optional | `output_path` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-72"></a>

### CR Cycle Images (Legacy)

Workflow ID `CR Cycle Images` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Images (Legacy) · wiring diagram](../docs-cn/art/node-072.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `image_list` | `IMAGE_LIST` | — |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-73"></a>

### CR Cycle Images Simple (Legacy)

Workflow ID `CR Cycle Images Simple` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Images Simple (Legacy) · wiring diagram](../docs-cn/art/node-073.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `image_list_simple` | `IMAGE_LIST_SIMPLE` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-74"></a>

### CR Cycle LoRAs (Legacy)

Workflow ID `CR Cycle LoRAs` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle LoRAs (Legacy) · wiring diagram](../docs-cn/art/node-074.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Off` / `Sequential` |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_list` | `LORA_LIST` | — |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-75"></a>

### CR Cycle Models (Legacy)

Workflow ID `CR Cycle Models` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Models (Legacy) · wiring diagram](../docs-cn/art/node-075.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Off` / `Sequential` |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `model_list` | `MODEL_LIST` | — |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `VAE` | `VAE` | VAE |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-76"></a>

### CR Cycle Text (Legacy)

Workflow ID `CR Cycle Text` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Text (Legacy) · wiring diagram](../docs-cn/art/node-076.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `text_list` | `TEXT_LIST` | — |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-77"></a>

### CR Cycle Text Simple (Legacy)

Workflow ID `CR Cycle Text Simple` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Text Simple (Legacy) · wiring diagram](../docs-cn/art/node-077.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `frame_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Optional | `text_1` | `STRING` | Text |
| Optional | `text_2` | `STRING` | Text |
| Optional | `text_3` | `STRING` | Text |
| Optional | `text_4` | `STRING` | Text |
| Optional | `text_5` | `STRING` | Text |
| Optional | `text_list_simple` | `TEXT_LIST_SIMPLE` | — |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-78"></a>

### CR Image List (Legacy)

Workflow ID `CR Image List` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Image List (Legacy) · wiring diagram](../docs-cn/art/node-078.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `alias1` | `STRING` | Text |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `alias2` | `STRING` | Text |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `alias3` | `STRING` | Text |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `alias4` | `STRING` | Text |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `alias5` | `STRING` | Text |
| Optional | `image_list` | `image_LIST` | — |
| Output 1 | `IMAGE_LIST` | `IMAGE_LIST` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-79"></a>

### CR Image List Simple (Legacy)

Workflow ID `CR Image List Simple` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Image List Simple (Legacy) · wiring diagram](../docs-cn/art/node-079.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `image_list_simple` | `IMAGE_LIST_SIMPLE` | — |
| Output 1 | `IMAGE_LIST_SIMPLE` | `IMAGE_LIST_SIMPLE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-80"></a>

### CR LoRA List (Legacy)

Workflow ID `CR LoRA List` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR LoRA List (Legacy) · wiring diagram](../docs-cn/art/node-080.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_name1` | `COMBO` | Dropdown |
| Required | `alias1` | `STRING` | Text |
| Required | `model_strength_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_strength_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name2` | `COMBO` | Dropdown |
| Required | `alias2` | `STRING` | Text |
| Required | `model_strength_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_strength_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name3` | `COMBO` | Dropdown |
| Required | `alias3` | `STRING` | Text |
| Required | `model_strength_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_strength_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_list` | `lora_LIST` | — |
| Output 1 | `LORA_LIST` | `LORA_LIST` | — |
| Output 2 | `show_text` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)
