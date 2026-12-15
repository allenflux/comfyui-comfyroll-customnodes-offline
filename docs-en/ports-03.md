# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [💊 CR Apply LoRA Stack](#node-21) | `CR Apply LoRA Stack` | 3 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR Load LoRA](#node-22) | `CR Load LoRA` | 6 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR LoRA Stack](#node-23) | `CR LoRA Stack` | 12 / 1 | `LORA_STACK` · `STRING` |
| [💊 CR Random LoRA Stack](#node-24) | `CR Random LoRA Stack` | 18 / 1 | `LORA_STACK` |
| [💊 CR Random Weight LoRA](#node-25) | `CR Random Weight LoRA` | 7 / 1 | `LORA_STACK` |
| [📉 CR XY From Folder](#node-26) | `CR XY From Folder` | 8 / 1 | `IMAGE` · `BOOLEAN` · `STRING` |
| [📉 CR XY Index](#node-27) | `CR XY Index` | 3 / 0 | `INT` · `STRING` |
| [📉 CR XY Interpolate](#node-28) | `CR XY Interpolate` | 10 / 0 | `FLOAT` · `STRING` · `BOOLEAN` |
| [📉 CR XY List](#node-29) | `CR XY List` | 9 / 0 | `STRING` · `BOOLEAN` |
| [📉 CR XY Save Grid Image](#node-30) | `CR XY Save Grid Image` | 5 / 2 | Output node |

<a name="node-21"></a>

### 💊 CR Apply LoRA Stack

Workflow ID `CR Apply LoRA Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

![💊 CR Apply LoRA Stack · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-22"></a>

### 💊 CR Load LoRA

Workflow ID `CR Load LoRA` · Menu `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

![💊 CR Load LoRA · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `switch` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-23"></a>

### 💊 CR LoRA Stack

Workflow ID `CR LoRA Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

![💊 CR LoRA Stack · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `switch_1` | `COMBO` | Dropdown |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `model_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `switch_2` | `COMBO` | Dropdown |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `model_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `switch_3` | `COMBO` | Dropdown |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `model_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-24"></a>

### 💊 CR Random LoRA Stack

Workflow ID `CR Random LoRA Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

![💊 CR Random LoRA Stack · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `exclusive_mode` | `COMBO` | Dropdown |
| Required | `stride` | `INT` | 1 to 1000 |
| Required | `force_randomize_after_stride` | `COMBO` | Dropdown |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `switch_1` | `COMBO` | Dropdown |
| Required | `chance_1` | `FLOAT` | 0.0 to 1.0 |
| Required | `model_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `switch_2` | `COMBO` | Dropdown |
| Required | `chance_2` | `FLOAT` | 0.0 to 1.0 |
| Required | `model_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `switch_3` | `COMBO` | Dropdown |
| Required | `chance_3` | `FLOAT` | 0.0 to 1.0 |
| Required | `model_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-25"></a>

### 💊 CR Random Weight LoRA

Workflow ID `CR Random Weight LoRA` · Menu `🧩 Comfyroll Studio/✨ Essential/💊 LoRA`

![💊 CR Random Weight LoRA · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `stride` | `INT` | 1 to 1000 |
| Required | `force_randomize_after_stride` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `switch` | `COMBO` | Dropdown |
| Required | `weight_min` | `FLOAT` | -10.0 to 10.0 |
| Required | `weight_max` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-26"></a>

### 📉 CR XY From Folder

Workflow ID `CR XY From Folder` · Menu `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

![📉 CR XY From Folder · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_folder` | `COMBO` | Dropdown |
| Required | `start_index` | `INT` | 0 to 10000 |
| Required | `end_index` | `INT` | 1 to 10000 |
| Required | `max_columns` | `INT` | 1 to 10000 |
| Required | `x_annotation` | `STRING` | Text |
| Required | `y_annotation` | `STRING` | Text |
| Required | `font_size` | `INT` | Integer |
| Required | `gap` | `INT` | Integer |
| Optional | `trigger` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `trigger` | `BOOLEAN` | Boolean |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-27"></a>

### 📉 CR XY Index

Workflow ID `CR XY Index` · Menu `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

![📉 CR XY Index · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `x_columns` | `INT` | 0.0 to 9999.0 |
| Required | `y_rows` | `INT` | 0.0 to 9999.0 |
| Required | `index` | `INT` | 0.0 to 9999.0 |
| Output 1 | `x` | `INT` | Integer |
| Output 2 | `y` | `INT` | Integer |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-28"></a>

### 📉 CR XY Interpolate

Workflow ID `CR XY Interpolate` · Menu `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

![📉 CR XY Interpolate · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `x_columns` | `INT` | 0.0 to 9999.0 |
| Required | `x_start_value` | `FLOAT` | 0.0 to 9999.0 |
| Required | `x_step` | `FLOAT` | 0.0 to 9999.0 |
| Required | `x_annotation_prepend` | `STRING` | Text |
| Required | `y_rows` | `INT` | 0.0 to 9999.0 |
| Required | `y_start_value` | `FLOAT` | 0.0 to 9999.0 |
| Required | `y_step` | `FLOAT` | 0.0 to 9999.0 |
| Required | `y_annotation_prepend` | `STRING` | Text |
| Required | `index` | `INT` | 0.0 to 9999.0 |
| Required | `gradient_profile` | `COMBO` | Dropdown |
| Output 1 | `X` | `FLOAT` | Float |
| Output 2 | `Y` | `FLOAT` | Float |
| Output 3 | `x_annotation` | `STRING` | Text |
| Output 4 | `y_annotation` | `STRING` | Text |
| Output 5 | `trigger` | `BOOLEAN` | Boolean |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-29"></a>

### 📉 CR XY List

Workflow ID `CR XY List` · Menu `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

![📉 CR XY List · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | 0.0 to 9999.0 |
| Required | `list1` | `STRING` | Text |
| Required | `x_prepend` | `STRING` | Text |
| Required | `x_append` | `STRING` | Text |
| Required | `x_annotation_prepend` | `STRING` | Text |
| Required | `list2` | `STRING` | Text |
| Required | `y_prepend` | `STRING` | Text |
| Required | `y_append` | `STRING` | Text |
| Required | `y_annotation_prepend` | `STRING` | Text |
| Output 1 | `X` | `STRING` | Text |
| Output 2 | `Y` | `STRING` | Text |
| Output 3 | `x_annotation` | `STRING` | Text |
| Output 4 | `y_annotation` | `STRING` | Text |
| Output 5 | `trigger` | `BOOLEAN` | Boolean |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-30"></a>

### 📉 CR XY Save Grid Image

Workflow ID `CR XY Save Grid Image` · Menu `🧩 Comfyroll Studio/✨ Essential/📉 XY Grid`

![📉 CR XY Save Grid Image · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Save` / `Preview` |
| Required | `output_folder` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `file_format` | `COMBO` | Dropdown |
| Optional | `output_path` | `STRING` | Text |
| Optional | `trigger` | `BOOLEAN` | Boolean |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
