# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)　·　[下一页](ports-12.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Encode Scheduled Prompts`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

![📝 CR Encode Scheduled Prompts · 接线图](art/node-101.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `current_prompt` | `STRING` | 文本 |
| 必填 | `next_prompt` | `STRING` | 文本 |
| 必填 | `weight` | `FLOAT` | -9999.0 ～ 9999.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-102"></a>

### 📝 CR Keyframe List

工作流标识 `CR Keyframe List`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/📝 Prompt`

![📝 CR Keyframe List · 接线图](art/node-102.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `keyframe_list` | `STRING` | 文本 |
| 必填 | `keyframe_format` | `COMBO` | 下拉选项 |
| 输出 1 | `keyframe_list` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-103"></a>

### 🔢 CR Gradient Float

工作流标识 `CR Gradient Float`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Gradient Float · 接线图](art/node-103.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `end_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `gradient_profile` | `COMBO` | 下拉选项 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-104"></a>

### 🔢 CR Gradient Integer

工作流标识 `CR Gradient Integer`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Gradient Integer · 接线图](art/node-104.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `end_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `gradient_profile` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-105"></a>

### 🔢 CR Increment Float

工作流标识 `CR Increment Float`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Increment Float · 接线图](art/node-105.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `FLOAT` | 0.0 ～ 9999.0 |
| 必填 | `step` | `FLOAT` | -9999.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-106"></a>

### 🔢 CR Increment Integer

工作流标识 `CR Increment Integer`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Increment Integer · 接线图](art/node-106.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_value` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `step` | `INT` | -9999.0 ～ 9999.0 |
| 必填 | `start_frame` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `frame_duration` | `INT` | 0.0 ～ 9999.0 |
| 必填 | `current_frame` | `INT` | 0.0 ～ 9999.0 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-107"></a>

### 🔢 CR Interpolate Latents

工作流标识 `CR Interpolate Latents`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate`

![🔢 CR Interpolate Latents · 接线图](art/node-107.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent1` | `LATENT` | 潜空间样本 |
| 必填 | `latent2` | `LATENT` | 潜空间样本 |
| 必填 | `weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `method` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-108"></a>

### 🛠️ CR Current Frame

工作流标识 `CR Current Frame`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

![🛠️ CR Current Frame · 接线图](art/node-108.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | -10000 ～ 10000 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 输出 1 | `index` | `INT` | 整数 |

<a name="node-109"></a>

### 🛠️ CR Debatch Frames

工作流标识 `CR Debatch Frames`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils`

![🛠️ CR Debatch Frames · 接线图](art/node-109.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `frames` | `IMAGE` | 图像批次 |
| 输出 1 | `debatched_frames` | `IMAGE` | 列表 |

<a name="node-110"></a>

### 🌁 CR Color Panel

工作流标识 `CR Color Panel`　·　菜单 `🧩 Comfyroll Studio/👾 Graphics/🌁 Layout`

![🌁 CR Color Panel · 接线图](art/node-110.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `panel_width` | `INT` | 8 ～ 4096 |
| 必填 | `panel_height` | `INT` | 8 ～ 4096 |
| 必填 | `fill_color` | `COMBO` | 下拉选项 |
| 可选 | `fill_color_hex` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-10.md)　·　[下一页](ports-12.md)
