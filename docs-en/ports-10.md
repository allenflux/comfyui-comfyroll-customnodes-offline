# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-09.md) · [Next](ports-11.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📋 CR Schedule Input Switch](#node-91) | `CR Schedule Input Switch` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Simple Schedule](#node-92) | `CR Simple Schedule` | 4 / 0 | `SCHEDULE` · `STRING` |
| [📑 CR Load Scheduled LoRAs](#node-93) | `CR Load Scheduled LoRAs` | 9 / 2 | `MODEL` · `CLIP` · `STRING` |
| [📑 CR Load Scheduled Models](#node-94) | `CR Load Scheduled Models` | 5 / 2 | `MODEL` · `CLIP` · `VAE` … |
| [📑 CR Prompt Scheduler](#node-95) | `CR Prompt Scheduler` | 5 / 5 | `STRING` · `FLOAT` |
| [📑 CR Simple Prompt Scheduler](#node-96) | `CR Simple Prompt Scheduler` | 3 / 0 | `STRING` · `FLOAT` |
| [📑 CR Simple Text Scheduler](#node-97) | `CR Simple Text Scheduler` | 2 / 0 | `STRING` |
| [📑 CR Simple Value Scheduler](#node-98) | `CR Simple Value Scheduler` | 2 / 0 | `INT` · `FLOAT` · `STRING` |
| [📑 CR Text Scheduler](#node-99) | `CR Text Scheduler` | 5 / 1 | `STRING` |
| [📑 CR Value Scheduler](#node-100) | `CR Value Scheduler` | 5 / 1 | `INT` · `FLOAT` · `STRING` |

<a name="node-91"></a>

### 📋 CR Schedule Input Switch

Workflow ID `CR Schedule Input Switch` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Schedule Input Switch · wiring diagram](../docs-cn/art/node-091.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Required | `schedule1` | `SCHEDULE` | — |
| Required | `schedule2` | `SCHEDULE` | — |
| Output 1 | `SCHEDULE` | `SCHEDULE` | — |
| Output 2 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-92"></a>

### 📋 CR Simple Schedule

Workflow ID `CR Simple Schedule` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Simple Schedule · wiring diagram](../docs-cn/art/node-092.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `schedule` | `STRING` | Text |
| Required | `schedule_type` | `COMBO` | Dropdown |
| Required | `schedule_alias` | `STRING` | Text |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Output 1 | `SCHEDULE` | `SCHEDULE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-93"></a>

### 📑 CR Load Scheduled LoRAs

Workflow ID `CR Load Scheduled LoRAs` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Load Scheduled LoRAs · wiring diagram](../docs-cn/art/node-093.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Off` / `Load default LoRA` / `Schedule` |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `schedule_alias` | `STRING` | Text |
| Required | `default_lora` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Optional | `lora_list` | `LORA_LIST` | — |
| Optional | `schedule` | `SCHEDULE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-94"></a>

### 📑 CR Load Scheduled Models

Workflow ID `CR Load Scheduled Models` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Load Scheduled Models · wiring diagram](../docs-cn/art/node-094.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Load default Model` / `Schedule` |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `schedule_alias` | `STRING` | Text |
| Required | `default_model` | `COMBO` | Dropdown |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Optional | `model_list` | `MODEL_LIST` | — |
| Optional | `schedule` | `SCHEDULE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `VAE` | `VAE` | VAE |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-95"></a>

### 📑 CR Prompt Scheduler

Workflow ID `CR Prompt Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Prompt Scheduler · wiring diagram](../docs-cn/art/node-095.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Default Prompt` / `Keyframe List` / `Schedule` |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `default_prompt` | `STRING` | Text |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Required | `interpolate_prompt` | `COMBO` | Dropdown |
| Optional | `schedule` | `SCHEDULE` | — |
| Optional | `schedule_alias` | `STRING` | Text |
| Optional | `keyframe_list` | `STRING` | Text |
| Optional | `prepend_text` | `STRING` | Text |
| Optional | `append_text` | `STRING` | Text |
| Output 1 | `current_prompt` | `STRING` | Text |
| Output 2 | `next_prompt` | `STRING` | Text |
| Output 3 | `weight` | `FLOAT` | Float |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-96"></a>

### 📑 CR Simple Prompt Scheduler

Workflow ID `CR Simple Prompt Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Prompt Scheduler · wiring diagram](../docs-cn/art/node-096.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `keyframe_list` | `STRING` | Text |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `keyframe_format` | `COMBO` | Dropdown |
| Output 1 | `current_prompt` | `STRING` | Text |
| Output 2 | `next_prompt` | `STRING` | Text |
| Output 3 | `weight` | `FLOAT` | Float |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-97"></a>

### 📑 CR Simple Text Scheduler

Workflow ID `CR Simple Text Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Text Scheduler · wiring diagram](../docs-cn/art/node-097.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `schedule` | `STRING` | Text |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-98"></a>

### 📑 CR Simple Value Scheduler

Workflow ID `CR Simple Value Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Value Scheduler · wiring diagram](../docs-cn/art/node-098.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `schedule` | `STRING` | Text |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-99"></a>

### 📑 CR Text Scheduler

Workflow ID `CR Text Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Text Scheduler · wiring diagram](../docs-cn/art/node-099.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Default Text` / `Schedule` |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `schedule_alias` | `STRING` | Text |
| Required | `default_text` | `STRING` | Text |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Optional | `schedule` | `SCHEDULE` | — |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-100"></a>

### 📑 CR Value Scheduler

Workflow ID `CR Value Scheduler` · Menu `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Value Scheduler · wiring diagram](../docs-cn/art/node-100.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Default Value` / `Schedule` |
| Required | `current_frame` | `INT` | 0.0 to 9999.0 |
| Required | `schedule_alias` | `STRING` | Text |
| Required | `default_value` | `FLOAT` | -9999.0 to 9999.0 |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Optional | `schedule` | `SCHEDULE` | — |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-09.md) · [Next](ports-11.md)
