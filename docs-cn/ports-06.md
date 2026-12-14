# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [⚙️ CR Latent Batch Size](#node-51) | `CR Latent Batch Size` | 2 / 0 | `LATENT` |
| [⚙️ CR Prompt Text](#node-52) | `CR Prompt Text` | 1 / 0 | `STRING` |
| [⚙️ CR VAE Decode](#node-53) | `CR VAE Decode` | 4 / 0 | `IMAGE` · `STRING` |
| [🌱 CR Seed](#node-54) | `CR Seed` | 1 / 0 | `INT` · `STRING` |
| [💾 CR Image Output](#node-55) | `CR Image Output` | 5 / 1 | `BOOLEAN` |
| [🔮 CR Select Model](#node-56) | `CR Select Model` | 6 / 0 | `MODEL` · `CLIP` · `VAE` … |
| [🔍 CR Apply Multi Upscale](#node-57) | `CR Apply Multi Upscale` | 5 / 0 | `IMAGE` · `STRING` |
| [🔍 CR Multi Upscale Stack](#node-58) | `CR Multi Upscale Stack` | 9 / 1 | `UPSCALE_STACK` · `STRING` |
| [🔍 CR Upscale Image](#node-59) | `CR Upscale Image` | 8 / 0 | `IMAGE` · `STRING` |
| [🔳 CR Aspect Ratio](#node-60) | `CR Aspect Ratio` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |

<a name="node-51"></a>

### ⚙️ CR Latent Batch Size

工作流标识 `CR Latent Batch Size`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Latent Batch Size · 接线图](art/node-051.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `batch_size` | `INT` | 1 ～ 999 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-52"></a>

### ⚙️ CR Prompt Text

工作流标识 `CR Prompt Text`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Prompt Text · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-53"></a>

### ⚙️ CR VAE Decode

工作流标识 `CR VAE Decode`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR VAE Decode · 接线图](art/node-053.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `tiled` | `BOOLEAN` | 布尔值 |
| 必填 | `circular` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-54"></a>

### 🌱 CR Seed

工作流标识 `CR Seed`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![🌱 CR Seed · 接线图](art/node-054.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-55"></a>

### 💾 CR Image Output

工作流标识 `CR Image Output`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![💾 CR Image Output · 接线图](art/node-055.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `output_type` | `COMBO` | 下拉选项 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `prefix_presets` | `COMBO` | 下拉选项 |
| 必填 | `file_format` | `COMBO` | 下拉选项 |
| 可选 | `trigger` | `BOOLEAN` | 布尔值 |
| 输出 1 | `trigger` | `BOOLEAN` | 布尔值 |

可作为工作流执行终点。

<a name="node-56"></a>

### 🔮 CR Select Model

工作流标识 `CR Select Model`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![🔮 CR Select Model · 接线图](art/node-056.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name1` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name2` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name3` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name4` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name5` | `COMBO` | 下拉选项 |
| 必填 | `select_model` | `INT` | 1 ～ 5 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |
| 输出 4 | `ckpt_name` | `STRING` | 文本 |
| 输出 5 | `show_help` | `STRING` | 文本 |

<a name="node-57"></a>

### 🔍 CR Apply Multi Upscale

工作流标识 `CR Apply Multi Upscale`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Apply Multi Upscale · 接线图](art/node-057.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `resampling_method` | `COMBO` | 下拉选项 |
| 必填 | `supersample` | `COMBO` | 下拉选项 |
| 必填 | `rounding_modulus` | `INT` | 8 ～ 1024 |
| 必填 | `upscale_stack` | `UPSCALE_STACK` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-58"></a>

### 🔍 CR Multi Upscale Stack

工作流标识 `CR Multi Upscale Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Multi Upscale Stack · 接线图](art/node-058.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `switch_1` | `COMBO` | 下拉选项 |
| 必填 | `upscale_model_1` | `COMBO` | 下拉选项 |
| 必填 | `rescale_factor_1` | `FLOAT` | 0.01 ～ 16.0 |
| 必填 | `switch_2` | `COMBO` | 下拉选项 |
| 必填 | `upscale_model_2` | `COMBO` | 下拉选项 |
| 必填 | `rescale_factor_2` | `FLOAT` | 0.01 ～ 16.0 |
| 必填 | `switch_3` | `COMBO` | 下拉选项 |
| 必填 | `upscale_model_3` | `COMBO` | 下拉选项 |
| 必填 | `rescale_factor_3` | `FLOAT` | 0.01 ～ 16.0 |
| 可选 | `upscale_stack` | `UPSCALE_STACK` | — |
| 输出 1 | `UPSCALE_STACK` | `UPSCALE_STACK` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-59"></a>

### 🔍 CR Upscale Image

工作流标识 `CR Upscale Image`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Upscale Image · 接线图](art/node-059.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `upscale_model` | `COMBO` | 下拉选项 |
| 必填 | `mode` | `COMBO` | `rescale` / `resize` |
| 必填 | `rescale_factor` | `FLOAT` | 0.01 ～ 16.0 |
| 必填 | `resize_width` | `INT` | 1 ～ 48000 |
| 必填 | `resampling_method` | `COMBO` | 下拉选项 |
| 必填 | `supersample` | `COMBO` | 下拉选项 |
| 必填 | `rounding_modulus` | `INT` | 8 ～ 1024 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-60"></a>

### 🔳 CR Aspect Ratio

工作流标识 `CR Aspect Ratio`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio · 接线图](art/node-060.svg)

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

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
