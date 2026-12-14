# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)　·　[下一页](ports-10.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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
| [📋 CR Output Schedule To File](#node-90) | `CR Output Schedule To File` | 4 / 0 | 执行终点 |

<a name="node-81"></a>

### CR Model List (Legacy)

工作流标识 `CR Model List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Model List (Legacy) · 接线图](art/node-081.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name1` | `COMBO` | 下拉选项 |
| 必填 | `alias1` | `STRING` | 文本 |
| 必填 | `ckpt_name2` | `COMBO` | 下拉选项 |
| 必填 | `alias2` | `STRING` | 文本 |
| 必填 | `ckpt_name3` | `COMBO` | 下拉选项 |
| 必填 | `alias3` | `STRING` | 文本 |
| 必填 | `ckpt_name4` | `COMBO` | 下拉选项 |
| 必填 | `alias4` | `STRING` | 文本 |
| 必填 | `ckpt_name5` | `COMBO` | 下拉选项 |
| 必填 | `alias5` | `STRING` | 文本 |
| 可选 | `model_list` | `MODEL_LIST` | — |
| 输出 1 | `MODEL_LIST` | `MODEL_LIST` | — |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-82"></a>

### CR Prompt List Keyframes (Legacy)

工作流标识 `CR Prompt List Keyframes`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Prompt List Keyframes (Legacy) · 接线图](art/node-082.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_list` | `PROMPT_LIST` | — |
| 必填 | `keyframe_format` | `COMBO` | 下拉选项 |
| 输出 1 | `keyframe_list` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-83"></a>

### CR Simple Prompt List (Legacy)

工作流标识 `CR Simple Prompt List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Simple Prompt List (Legacy) · 接线图](art/node-083.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt_1` | `STRING` | 文本 |
| 必填 | `prompt_2` | `STRING` | 文本 |
| 必填 | `prompt_3` | `STRING` | 文本 |
| 必填 | `prompt_4` | `STRING` | 文本 |
| 必填 | `prompt_5` | `STRING` | 文本 |
| 可选 | `simple_prompt_list` | `SIMPLE_PROMPT_LIST` | — |
| 输出 1 | `SIMPLE_PROMPT_LIST` | `SIMPLE_PROMPT_LIST` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-84"></a>

### CR Simple Prompt List Keyframes (Legacy)

工作流标识 `CR Simple Prompt List Keyframes`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Simple Prompt List Keyframes (Legacy) · 接线图](art/node-084.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `simple_prompt_list` | `SIMPLE_PROMPT_LIST` | — |
| 必填 | `keyframe_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `transition_type` | `COMBO` | 下拉选项 |
| 必填 | `transition_speed` | `COMBO` | 下拉选项 |
| 必填 | `transition_profile` | `COMBO` | 下拉选项 |
| 必填 | `keyframe_format` | `COMBO` | 下拉选项 |
| 输出 1 | `keyframe_list` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-85"></a>

### CR Text List Simple (Legacy)

工作流标识 `CR Text List Simple`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Text List Simple (Legacy) · 接线图](art/node-085.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `text_1` | `STRING` | 文本 |
| 可选 | `text_2` | `STRING` | 文本 |
| 可选 | `text_3` | `STRING` | 文本 |
| 可选 | `text_4` | `STRING` | 文本 |
| 可选 | `text_5` | `STRING` | 文本 |
| 可选 | `text_list_simple` | `TEXT_LIST_SIMPLE` | — |
| 输出 1 | `TEXT_LIST_SIMPLE` | `TEXT_LIST_SIMPLE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-86"></a>

### 📋 CR Bit Schedule

工作流标识 `CR Bit Schedule`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Bit Schedule · 接线图](art/node-086.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `binary_string` | `STRING` | 文本 |
| 必填 | `interval` | `INT` | 1 ～ 99999 |
| 必填 | `loops` | `INT` | 1 ～ 99999 |
| 输出 1 | `SCHEDULE` | `STRING` | 文本 |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-87"></a>

### 📋 CR Central Schedule

工作流标识 `CR Central Schedule`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Central Schedule · 接线图](art/node-087.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `schedule_1` | `STRING` | 文本 |
| 必填 | `schedule_type1` | `COMBO` | 下拉选项 |
| 必填 | `schedule_alias1` | `STRING` | 文本 |
| 必填 | `schedule_2` | `STRING` | 文本 |
| 必填 | `schedule_type2` | `COMBO` | 下拉选项 |
| 必填 | `schedule_alias2` | `STRING` | 文本 |
| 必填 | `schedule_3` | `STRING` | 文本 |
| 必填 | `schedule_type3` | `COMBO` | 下拉选项 |
| 必填 | `schedule_alias3` | `STRING` | 文本 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 可选 | `schedule` | `SCHEDULE` | — |
| 输出 1 | `SCHEDULE` | `SCHEDULE` | — |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-88"></a>

### 📋 CR Combine Schedules

工作流标识 `CR Combine Schedules`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Combine Schedules · 接线图](art/node-088.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `schedule_1` | `SCHEDULE` | — |
| 可选 | `schedule_2` | `SCHEDULE` | — |
| 可选 | `schedule_3` | `SCHEDULE` | — |
| 可选 | `schedule_4` | `SCHEDULE` | — |
| 输出 1 | `SCHEDULE` | `SCHEDULE` | — |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-89"></a>

### 📋 CR Load Schedule From File

工作流标识 `CR Load Schedule From File`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Load Schedule From File · 接线图](art/node-089.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 必填 | `file_extension` | `COMBO` | 下拉选项 |
| 输出 1 | `SCHEDULE` | `SCHEDULE` | — |
| 输出 2 | `show_text` | `STRING` | 文本 |

<a name="node-90"></a>

### 📋 CR Output Schedule To File

工作流标识 `CR Output Schedule To File`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Output Schedule To File · 接线图](art/node-090.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `output_file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 必填 | `file_extension` | `COMBO` | 下拉选项 |
| 必填 | `schedule` | `SCHEDULE` | — |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)　·　[下一页](ports-10.md)
