# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Latent Batch Size` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Latent Batch Size · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `batch_size` | `INT` | 1 to 999 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-52"></a>

### ⚙️ CR Prompt Text

Workflow ID `CR Prompt Text` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR Prompt Text · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt` | `STRING` | Text |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-53"></a>

### ⚙️ CR VAE Decode

Workflow ID `CR VAE Decode` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![⚙️ CR VAE Decode · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `vae` | `VAE` | VAE |
| Required | `tiled` | `BOOLEAN` | Boolean |
| Required | `circular` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-54"></a>

### 🌱 CR Seed

Workflow ID `CR Seed` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![🌱 CR Seed · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `INT` | Integer |
| Output 1 | `seed` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-55"></a>

### 💾 CR Image Output

Workflow ID `CR Image Output` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![💾 CR Image Output · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `output_type` | `COMBO` | Dropdown |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `prefix_presets` | `COMBO` | Dropdown |
| Required | `file_format` | `COMBO` | Dropdown |
| Optional | `trigger` | `BOOLEAN` | Boolean |
| Output 1 | `trigger` | `BOOLEAN` | Boolean |

This node can serve as a workflow output.

<a name="node-56"></a>

### 🔮 CR Select Model

Workflow ID `CR Select Model` · Menu `🧩 Comfyroll Studio/✨ Essential/📦 Core`

![🔮 CR Select Model · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name1` | `COMBO` | Dropdown |
| Required | `ckpt_name2` | `COMBO` | Dropdown |
| Required | `ckpt_name3` | `COMBO` | Dropdown |
| Required | `ckpt_name4` | `COMBO` | Dropdown |
| Required | `ckpt_name5` | `COMBO` | Dropdown |
| Required | `select_model` | `INT` | 1 to 5 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `VAE` | `VAE` | VAE |
| Output 4 | `ckpt_name` | `STRING` | Text |
| Output 5 | `show_help` | `STRING` | Text |

<a name="node-57"></a>

### 🔍 CR Apply Multi Upscale

Workflow ID `CR Apply Multi Upscale` · Menu `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Apply Multi Upscale · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `resampling_method` | `COMBO` | Dropdown |
| Required | `supersample` | `COMBO` | Dropdown |
| Required | `rounding_modulus` | `INT` | 8 to 1024 |
| Required | `upscale_stack` | `UPSCALE_STACK` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-58"></a>

### 🔍 CR Multi Upscale Stack

Workflow ID `CR Multi Upscale Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Multi Upscale Stack · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `switch_1` | `COMBO` | Dropdown |
| Required | `upscale_model_1` | `COMBO` | Dropdown |
| Required | `rescale_factor_1` | `FLOAT` | 0.01 to 16.0 |
| Required | `switch_2` | `COMBO` | Dropdown |
| Required | `upscale_model_2` | `COMBO` | Dropdown |
| Required | `rescale_factor_2` | `FLOAT` | 0.01 to 16.0 |
| Required | `switch_3` | `COMBO` | Dropdown |
| Required | `upscale_model_3` | `COMBO` | Dropdown |
| Required | `rescale_factor_3` | `FLOAT` | 0.01 to 16.0 |
| Optional | `upscale_stack` | `UPSCALE_STACK` | — |
| Output 1 | `UPSCALE_STACK` | `UPSCALE_STACK` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-59"></a>

### 🔍 CR Upscale Image

Workflow ID `CR Upscale Image` · Menu `🧩 Comfyroll Studio/✨ Essential/🔍 Upscale`

![🔍 CR Upscale Image · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `upscale_model` | `COMBO` | Dropdown |
| Required | `mode` | `COMBO` | `rescale` / `resize` |
| Required | `rescale_factor` | `FLOAT` | 0.01 to 16.0 |
| Required | `resize_width` | `INT` | 1 to 48000 |
| Required | `resampling_method` | `COMBO` | Dropdown |
| Required | `supersample` | `COMBO` | Dropdown |
| Required | `rounding_modulus` | `INT` | 8 to 1024 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-60"></a>

### 🔳 CR Aspect Ratio

Workflow ID `CR Aspect Ratio` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 8192 |
| Required | `height` | `INT` | 64 to 8192 |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `swap_dimensions` | `COMBO` | Dropdown |
| Required | `upscale_factor` | `FLOAT` | 0.1 to 100.0 |
| Required | `prescale_factor` | `FLOAT` | 0.1 to 100.0 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `upscale_factor` | `FLOAT` | Float |
| Output 4 | `prescale_factor` | `FLOAT` | Float |
| Output 5 | `batch_size` | `INT` | Integer |
| Output 6 | `empty_latent` | `LATENT` | Latent samples |
| Output 7 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
