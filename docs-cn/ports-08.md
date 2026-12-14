# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [⌨️ CR Output Flow Frames](#node-71) | `CR Output Flow Frames` | 4 / 2 | 执行终点 |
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

工作流标识 `CR Output Flow Frames`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Output Flow Frames · 接线图](art/node-071.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `output_folder` | `COMBO` | 下拉选项 |
| 必填 | `current_image` | `IMAGE` | 图像批次 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `current_frame` | `INT` | 接线输入 |
| 可选 | `interpolated_img` | `IMAGE` | 图像批次 |
| 可选 | `output_path` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-72"></a>

### CR Cycle Images (Legacy)

工作流标识 `CR Cycle Images`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Images (Legacy) · 接线图](art/node-072.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `image_list` | `IMAGE_LIST` | — |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-73"></a>

### CR Cycle Images Simple (Legacy)

工作流标识 `CR Cycle Images Simple`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Images Simple (Legacy) · 接线图](art/node-073.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 可选 | `image_list_simple` | `IMAGE_LIST_SIMPLE` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-74"></a>

### CR Cycle LoRAs (Legacy)

工作流标识 `CR Cycle LoRAs`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle LoRAs (Legacy) · 接线图](art/node-074.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Off` / `Sequential` |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_list` | `LORA_LIST` | — |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-75"></a>

### CR Cycle Models (Legacy)

工作流标识 `CR Cycle Models`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Models (Legacy) · 接线图](art/node-075.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Off` / `Sequential` |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `model_list` | `MODEL_LIST` | — |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-76"></a>

### CR Cycle Text (Legacy)

工作流标识 `CR Cycle Text`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Text (Legacy) · 接线图](art/node-076.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `text_list` | `TEXT_LIST` | — |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-77"></a>

### CR Cycle Text Simple (Legacy)

工作流标识 `CR Cycle Text Simple`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Cycle Text Simple (Legacy) · 接线图](art/node-077.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `frame_interval` | `INT` | 0 ～ 999 |
| 必填 | `loops` | `INT` | 1 ～ 1000 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 可选 | `text_1` | `STRING` | 文本 |
| 可选 | `text_2` | `STRING` | 文本 |
| 可选 | `text_3` | `STRING` | 文本 |
| 可选 | `text_4` | `STRING` | 文本 |
| 可选 | `text_5` | `STRING` | 文本 |
| 可选 | `text_list_simple` | `TEXT_LIST_SIMPLE` | — |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-78"></a>

### CR Image List (Legacy)

工作流标识 `CR Image List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Image List (Legacy) · 接线图](art/node-078.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `alias1` | `STRING` | 文本 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `alias2` | `STRING` | 文本 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `alias3` | `STRING` | 文本 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `alias4` | `STRING` | 文本 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 可选 | `alias5` | `STRING` | 文本 |
| 可选 | `image_list` | `image_LIST` | — |
| 输出 1 | `IMAGE_LIST` | `IMAGE_LIST` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-79"></a>

### CR Image List Simple (Legacy)

工作流标识 `CR Image List Simple`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR Image List Simple (Legacy) · 接线图](art/node-079.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 可选 | `image_list_simple` | `IMAGE_LIST_SIMPLE` | — |
| 输出 1 | `IMAGE_LIST_SIMPLE` | `IMAGE_LIST_SIMPLE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-80"></a>

### CR LoRA List (Legacy)

工作流标识 `CR LoRA List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/💀 Legacy`

![CR LoRA List (Legacy) · 接线图](art/node-080.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name1` | `COMBO` | 下拉选项 |
| 必填 | `alias1` | `STRING` | 文本 |
| 必填 | `model_strength_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_strength_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name2` | `COMBO` | 下拉选项 |
| 必填 | `alias2` | `STRING` | 文本 |
| 必填 | `model_strength_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_strength_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name3` | `COMBO` | 下拉选项 |
| 必填 | `alias3` | `STRING` | 文本 |
| 必填 | `model_strength_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_strength_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_list` | `lora_LIST` | — |
| 输出 1 | `LORA_LIST` | `LORA_LIST` | — |
| 输出 2 | `show_text` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)
