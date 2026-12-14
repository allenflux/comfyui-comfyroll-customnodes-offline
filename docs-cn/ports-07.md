# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🔳 CR Aspect Ratio Banners](#node-61) | `CR Aspect Ratio Banners` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR Aspect Ratio Social Media](#node-62) | `CR Aspect Ratio Social Media` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SD1.5 Aspect Ratio](#node-63) | `CR SD1.5 Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SDXL Aspect Ratio](#node-64) | `CR SDXL Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR\_Aspect Ratio For Print](#node-65) | `CR_Aspect Ratio For Print` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🕹️ CR Apply ControlNet](#node-66) | `CR Apply ControlNet` | 5 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Apply Multi-ControlNet](#node-67) | `CR Apply Multi-ControlNet` | 4 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Multi-ControlNet Stack](#node-68) | `CR Multi-ControlNet Stack` | 0 / 19 | `CONTROL_NET_STACK` · `STRING` |
| [⌨️ CR Load Animation Frames](#node-69) | `CR Load Animation Frames` | 3 / 0 | `IMAGE` · `STRING` |
| [⌨️ CR Load Flow Frames](#node-70) | `CR Load Flow Frames` | 4 / 2 | `IMAGE` · `INT` · `STRING` |

<a name="node-61"></a>

### 🔳 CR Aspect Ratio Banners

工作流标识 `CR Aspect Ratio Banners`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio Banners · 接线图](art/node-061.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `prescale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `prescale_factor` | `FLOAT` | 浮点数 |
| 输出 5 | `batch_size` | `INT` | 整数 |
| 输出 6 | `empty_latent` | `LATENT` | 潜空间样本 |
| 输出 7 | `show_help` | `STRING` | 文本 |

<a name="node-62"></a>

### 🔳 CR Aspect Ratio Social Media

工作流标识 `CR Aspect Ratio Social Media`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio Social Media · 接线图](art/node-062.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `prescale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `prescale_factor` | `FLOAT` | 浮点数 |
| 输出 5 | `batch_size` | `INT` | 整数 |
| 输出 6 | `empty_latent` | `LATENT` | 潜空间样本 |
| 输出 7 | `show_help` | `STRING` | 文本 |

<a name="node-63"></a>

### 🔳 CR SD1.5 Aspect Ratio

工作流标识 `CR SD1.5 Aspect Ratio`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR SD1.5 Aspect Ratio · 接线图](art/node-063.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `batch_size` | `INT` | 整数 |
| 输出 5 | `empty_latent` | `LATENT` | 潜空间样本 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-64"></a>

### 🔳 CR SDXL Aspect Ratio

工作流标识 `CR SDXL Aspect Ratio`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR SDXL Aspect Ratio · 接线图](art/node-064.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `batch_size` | `INT` | 整数 |
| 输出 5 | `empty_latent` | `LATENT` | 潜空间样本 |
| 输出 6 | `show_help` | `STRING` | 文本 |

<a name="node-65"></a>

### 🔳 CR\_Aspect Ratio For Print

工作流标识 `CR_Aspect Ratio For Print`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR_Aspect Ratio For Print · 接线图](art/node-065.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 64 ～ 8192 |
| 必填 | `height` | `INT` | 64 ～ 8192 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `swap_dimensions` | `COMBO` | 下拉选项 |
| 必填 | `upscale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `prescale_factor` | `FLOAT` | 0.1 ～ 100.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `upscale_factor` | `FLOAT` | 浮点数 |
| 输出 4 | `prescale_factor` | `FLOAT` | 浮点数 |
| 输出 5 | `batch_size` | `INT` | 整数 |
| 输出 6 | `empty_latent` | `LATENT` | 潜空间样本 |
| 输出 7 | `show_help` | `STRING` | 文本 |

<a name="node-66"></a>

### 🕹️ CR Apply ControlNet

工作流标识 `CR Apply ControlNet`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Apply ControlNet · 接线图](art/node-066.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `switch` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-67"></a>

### 🕹️ CR Apply Multi-ControlNet

工作流标识 `CR Apply Multi-ControlNet`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Apply Multi-ControlNet · 接线图](art/node-067.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_positive` | `CONDITIONING` | 条件数据 |
| 必填 | `base_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `switch` | `COMBO` | 下拉选项 |
| 必填 | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `base_pos` | `CONDITIONING` | 条件数据 |
| 输出 2 | `base_neg` | `CONDITIONING` | 条件数据 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-68"></a>

### 🕹️ CR Multi-ControlNet Stack

工作流标识 `CR Multi-ControlNet Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Multi-ControlNet Stack · 接线图](art/node-068.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `switch_1` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_1` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_strength_1` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `start_percent_1` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `end_percent_1` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `switch_2` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_2` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_strength_2` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `start_percent_2` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `end_percent_2` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `switch_3` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_3` | `COMBO` | 下拉选项 |
| 可选 | `controlnet_strength_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `start_percent_3` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `end_percent_3` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `CONTROLNET_STACK` | `CONTROL_NET_STACK` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-69"></a>

### ⌨️ CR Load Animation Frames

工作流标识 `CR Load Animation Frames`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Load Animation Frames · 接线图](art/node-069.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_sequence_folder` | `COMBO` | 下拉选项 |
| 必填 | `start_index` | `INT` | 1 ～ 10000 |
| 必填 | `max_frames` | `INT` | 1 ～ 10000 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-70"></a>

### ⌨️ CR Load Flow Frames

工作流标识 `CR Load Flow Frames`　·　菜单 `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Load Flow Frames · 接线图](art/node-070.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_folder` | `COMBO` | 下拉选项 |
| 必填 | `sort_by` | `COMBO` | 下拉选项 |
| 必填 | `current_frame` | `INT` | 接线输入 |
| 必填 | `skip_start_frames` | `INT` | 0 ～ 10000 |
| 可选 | `input_path` | `STRING` | 文本 |
| 可选 | `file_pattern` | `STRING` | 文本 |
| 输出 1 | `current_image` | `IMAGE` | 图像批次 |
| 输出 2 | `previous_image` | `IMAGE` | 图像批次 |
| 输出 3 | `current_frame` | `INT` | 整数 |
| 输出 4 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
