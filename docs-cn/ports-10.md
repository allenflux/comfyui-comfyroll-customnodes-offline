# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-09.md)　·　[下一页](ports-11.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Schedule Input Switch`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Schedule Input Switch · 接线图](art/node-091.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 必填 | `schedule1` | `SCHEDULE` | — |
| 必填 | `schedule2` | `SCHEDULE` | — |
| 输出 1 | `SCHEDULE` | `SCHEDULE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-92"></a>

### 📋 CR Simple Schedule

工作流标识 `CR Simple Schedule`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📋 Schedule`

![📋 CR Simple Schedule · 接线图](art/node-092.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `schedule` | `STRING` | 文本 |
| 必填 | `schedule_type` | `COMBO` | 下拉选项 |
| 必填 | `schedule_alias` | `STRING` | 文本 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 输出 1 | `SCHEDULE` | `SCHEDULE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-93"></a>

### 📑 CR Load Scheduled LoRAs

工作流标识 `CR Load Scheduled LoRAs`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Load Scheduled LoRAs · 接线图](art/node-093.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Off` / `Load default LoRA` / `Schedule` |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `schedule_alias` | `STRING` | 文本 |
| 必填 | `default_lora` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 可选 | `lora_list` | `LORA_LIST` | — |
| 可选 | `schedule` | `SCHEDULE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-94"></a>

### 📑 CR Load Scheduled Models

工作流标识 `CR Load Scheduled Models`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Load Scheduled Models · 接线图](art/node-094.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Load default Model` / `Schedule` |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `schedule_alias` | `STRING` | 文本 |
| 必填 | `default_model` | `COMBO` | 下拉选项 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 可选 | `model_list` | `MODEL_LIST` | — |
| 可选 | `schedule` | `SCHEDULE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-95"></a>

### 📑 CR Prompt Scheduler

工作流标识 `CR Prompt Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Prompt Scheduler · 接线图](art/node-095.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Default Prompt` / `Keyframe List` / `Schedule` |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `default_prompt` | `STRING` | 文本 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 必填 | `interpolate_prompt` | `COMBO` | 下拉选项 |
| 可选 | `schedule` | `SCHEDULE` | — |
| 可选 | `schedule_alias` | `STRING` | 文本 |
| 可选 | `keyframe_list` | `STRING` | 文本 |
| 可选 | `prepend_text` | `STRING` | 文本 |
| 可选 | `append_text` | `STRING` | 文本 |
| 输出 1 | `current_prompt` | `STRING` | 文本 |
| 输出 2 | `next_prompt` | `STRING` | 文本 |
| 输出 3 | `weight` | `FLOAT` | 浮点数 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-96"></a>

### 📑 CR Simple Prompt Scheduler

工作流标识 `CR Simple Prompt Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Prompt Scheduler · 接线图](art/node-096.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keyframe_list` | `STRING` | 文本 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `keyframe_format` | `COMBO` | 下拉选项 |
| 输出 1 | `current_prompt` | `STRING` | 文本 |
| 输出 2 | `next_prompt` | `STRING` | 文本 |
| 输出 3 | `weight` | `FLOAT` | 浮点数 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-97"></a>

### 📑 CR Simple Text Scheduler

工作流标识 `CR Simple Text Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Text Scheduler · 接线图](art/node-097.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `schedule` | `STRING` | 文本 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-98"></a>

### 📑 CR Simple Value Scheduler

工作流标识 `CR Simple Value Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Simple Value Scheduler · 接线图](art/node-098.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `schedule` | `STRING` | 文本 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-99"></a>

### 📑 CR Text Scheduler

工作流标识 `CR Text Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Text Scheduler · 接线图](art/node-099.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Default Text` / `Schedule` |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `schedule_alias` | `STRING` | 文本 |
| 必填 | `default_text` | `STRING` | 文本 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 可选 | `schedule` | `SCHEDULE` | — |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-100"></a>

### 📑 CR Value Scheduler

工作流标识 `CR Value Scheduler`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers`

![📑 CR Value Scheduler · 接线图](art/node-100.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Default Value` / `Schedule` |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `schedule_alias` | `STRING` | 文本 |
| 必填 | `default_value` | `FLOAT` | -9999.0 ～ 9999.0 |
| 必填 | `schedule_format` | `COMBO` | 下拉选项 |
| 可选 | `schedule` | `SCHEDULE` | — |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-09.md)　·　[下一页](ports-11.md)
