# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-08.md) · [Next](ports-10.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CR Model List (Legacy)](#node-81) | `CR Model List` | 10 / 1 | `MODEL_LIST` · `STRING` |
| [CR Prompt List Keyframes (Legacy)](#node-82) | `CR Prompt List Keyframes` | 2 / 0 | `STRING` |
| [CR Simple Prompt List (Legacy)](#node-83) | `CR Simple Prompt List` | 5 / 1 | `SIMPLE_PROMPT_LIST` · `STRING` |
| [CR Simple Prompt List Keyframes (Legacy)](#node-84) | `CR Simple Prompt List Keyframes` | 7 / 0 | `STRING` |
| [CR Text List Simple (Legacy)](#node-85) | `CR Text List Simple` | 0 / 6 | `TEXT_LIST_SIMPLE` · `STRING` |
| [📋 CR Bit Schedule](#node-86) | `CR Bit Schedule` | 3 / 0 | `STRING` |
| [📋 CR Central Schedule](#node-87) | `CR Central Schedule` | 10 / 1 | `SCHEDULE` · `STRING` |
| [📋 CR Combine Schedules](#node-88) | `CR Combine Schedules` | 0 / 4 | `SCHEDULE` · `STRING` |
| [📋 CR Load Schedule From File](#node-89) | `CR Load Schedule From File` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Output Schedule To File](#node-90) | `CR Output Schedule To File` | 4 / 0 | Output node |

<a name="node-81"></a>

### CR Model List (Legacy)

Workflow ID `CR Model List` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Model List (Legacy) · wiring diagram](../docs-cn/art/node-081.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name1` | `COMBO` | Dropdown |
| Required | `alias1` | `STRING` | Text |
| Required | `ckpt_name2` | `COMBO` | Dropdown |
| Required | `alias2` | `STRING` | Text |
| Required | `ckpt_name3` | `COMBO` | Dropdown |
| Required | `alias3` | `STRING` | Text |
| Required | `ckpt_name4` | `COMBO` | Dropdown |
| Required | `alias4` | `STRING` | Text |
| Required | `ckpt_name5` | `COMBO` | Dropdown |
| Required | `alias5` | `STRING` | Text |
| Optional | `model_list` | `MODEL_LIST` | — |
| Output 1 | `MODEL_LIST` | `MODEL_LIST` | — |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-82"></a>

### CR Prompt List Keyframes (Legacy)

Workflow ID `CR Prompt List Keyframes` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Prompt List Keyframes (Legacy) · wiring diagram](../docs-cn/art/node-082.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_list` | `PROMPT_LIST` | — |
| Required | `keyframe_format` | `COMBO` | Dropdown |
| Output 1 | `keyframe_list` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-83"></a>

### CR Simple Prompt List (Legacy)

Workflow ID `CR Simple Prompt List` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Simple Prompt List (Legacy) · wiring diagram](../docs-cn/art/node-083.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt_1` | `STRING` | Text |
| Required | `prompt_2` | `STRING` | Text |
| Required | `prompt_3` | `STRING` | Text |
| Required | `prompt_4` | `STRING` | Text |
| Required | `prompt_5` | `STRING` | Text |
| Optional | `simple_prompt_list` | `SIMPLE_PROMPT_LIST` | — |
| Output 1 | `SIMPLE_PROMPT_LIST` | `SIMPLE_PROMPT_LIST` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-84"></a>

### CR Simple Prompt List Keyframes (Legacy)

Workflow ID `CR Simple Prompt List Keyframes` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Simple Prompt List Keyframes (Legacy) · wiring diagram](../docs-cn/art/node-084.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `simple_prompt_list` | `SIMPLE_PROMPT_LIST` | — |
| Required | `keyframe_interval` | `INT` | 0 to 999 |
| Required | `loops` | `INT` | 1 to 1000 |
| Required | `transition_type` | `COMBO` | Dropdown |
| Required | `transition_speed` | `COMBO` | Dropdown |
| Required | `transition_profile` | `COMBO` | Dropdown |
| Required | `keyframe_format` | `COMBO` | Dropdown |
| Output 1 | `keyframe_list` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-85"></a>

### CR Text List Simple (Legacy)

Workflow ID `CR Text List Simple` · Menu `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Text List Simple (Legacy) · wiring diagram](../docs-cn/art/node-085.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `text_1` | `STRING` | Text |
| Optional | `text_2` | `STRING` | Text |
| Optional | `text_3` | `STRING` | Text |
| Optional | `text_4` | `STRING` | Text |
| Optional | `text_5` | `STRING` | Text |
| Optional | `text_list_simple` | `TEXT_LIST_SIMPLE` | — |
| Output 1 | `TEXT_LIST_SIMPLE` | `TEXT_LIST_SIMPLE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-86"></a>

### 📋 CR Bit Schedule

Workflow ID `CR Bit Schedule` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Bit Schedule · wiring diagram](../docs-cn/art/node-086.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `binary_string` | `STRING` | Text |
| Required | `interval` | `INT` | 1 to 99999 |
| Required | `loops` | `INT` | 1 to 99999 |
| Output 1 | `SCHEDULE` | `STRING` | Text |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-87"></a>

### 📋 CR Central Schedule

Workflow ID `CR Central Schedule` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Central Schedule · wiring diagram](../docs-cn/art/node-087.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `schedule_1` | `STRING` | Text |
| Required | `schedule_type1` | `COMBO` | Dropdown |
| Required | `schedule_alias1` | `STRING` | Text |
| Required | `schedule_2` | `STRING` | Text |
| Required | `schedule_type2` | `COMBO` | Dropdown |
| Required | `schedule_alias2` | `STRING` | Text |
| Required | `schedule_3` | `STRING` | Text |
| Required | `schedule_type3` | `COMBO` | Dropdown |
| Required | `schedule_alias3` | `STRING` | Text |
| Required | `schedule_format` | `COMBO` | Dropdown |
| Optional | `schedule` | `SCHEDULE` | — |
| Output 1 | `SCHEDULE` | `SCHEDULE` | — |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-88"></a>

### 📋 CR Combine Schedules

Workflow ID `CR Combine Schedules` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Combine Schedules · wiring diagram](../docs-cn/art/node-088.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `schedule_1` | `SCHEDULE` | — |
| Optional | `schedule_2` | `SCHEDULE` | — |
| Optional | `schedule_3` | `SCHEDULE` | — |
| Optional | `schedule_4` | `SCHEDULE` | — |
| Output 1 | `SCHEDULE` | `SCHEDULE` | — |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-89"></a>

### 📋 CR Load Schedule From File

Workflow ID `CR Load Schedule From File` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Load Schedule From File · wiring diagram](../docs-cn/art/node-089.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Required | `file_extension` | `COMBO` | Dropdown |
| Output 1 | `SCHEDULE` | `SCHEDULE` | — |
| Output 2 | `show_text` | `STRING` | Text |

<a name="node-90"></a>

### 📋 CR Output Schedule To File

Workflow ID `CR Output Schedule To File` · Menu `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Output Schedule To File · wiring diagram](../docs-cn/art/node-090.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `output_file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Required | `file_extension` | `COMBO` | Dropdown |
| Required | `schedule` | `SCHEDULE` | — |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-08.md) · [Next](ports-10.md)
