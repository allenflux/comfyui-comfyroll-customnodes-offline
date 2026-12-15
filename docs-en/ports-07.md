# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CR Aspect Ratio Banners` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio Banners · wiring diagram](../docs-cn/art/node-061.svg)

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

<a name="node-62"></a>

### 🔳 CR Aspect Ratio Social Media

Workflow ID `CR Aspect Ratio Social Media` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR Aspect Ratio Social Media · wiring diagram](../docs-cn/art/node-062.svg)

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

<a name="node-63"></a>

### 🔳 CR SD1.5 Aspect Ratio

Workflow ID `CR SD1.5 Aspect Ratio` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR SD1.5 Aspect Ratio · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 8192 |
| Required | `height` | `INT` | 64 to 8192 |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `swap_dimensions` | `COMBO` | Dropdown |
| Required | `upscale_factor` | `FLOAT` | 0.1 to 100.0 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `upscale_factor` | `FLOAT` | Float |
| Output 4 | `batch_size` | `INT` | Integer |
| Output 5 | `empty_latent` | `LATENT` | Latent samples |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-64"></a>

### 🔳 CR SDXL Aspect Ratio

Workflow ID `CR SDXL Aspect Ratio` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR SDXL Aspect Ratio · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 8192 |
| Required | `height` | `INT` | 64 to 8192 |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `swap_dimensions` | `COMBO` | Dropdown |
| Required | `upscale_factor` | `FLOAT` | 0.1 to 100.0 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `upscale_factor` | `FLOAT` | Float |
| Output 4 | `batch_size` | `INT` | Integer |
| Output 5 | `empty_latent` | `LATENT` | Latent samples |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-65"></a>

### 🔳 CR\_Aspect Ratio For Print

Workflow ID `CR_Aspect Ratio For Print` · Menu `🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio`

![🔳 CR_Aspect Ratio For Print · wiring diagram](../docs-cn/art/node-065.svg)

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

<a name="node-66"></a>

### 🕹️ CR Apply ControlNet

Workflow ID `CR Apply ControlNet` · Menu `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Apply ControlNet · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `switch` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-67"></a>

### 🕹️ CR Apply Multi-ControlNet

Workflow ID `CR Apply Multi-ControlNet` · Menu `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Apply Multi-ControlNet · wiring diagram](../docs-cn/art/node-067.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_positive` | `CONDITIONING` | Conditioning |
| Required | `base_negative` | `CONDITIONING` | Conditioning |
| Required | `switch` | `COMBO` | Dropdown |
| Required | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `base_pos` | `CONDITIONING` | Conditioning |
| Output 2 | `base_neg` | `CONDITIONING` | Conditioning |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-68"></a>

### 🕹️ CR Multi-ControlNet Stack

Workflow ID `CR Multi-ControlNet Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet`

![🕹️ CR Multi-ControlNet Stack · wiring diagram](../docs-cn/art/node-068.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `switch_1` | `COMBO` | Dropdown |
| Optional | `controlnet_1` | `COMBO` | Dropdown |
| Optional | `controlnet_strength_1` | `FLOAT` | -10.0 to 10.0 |
| Optional | `start_percent_1` | `FLOAT` | 0.0 to 1.0 |
| Optional | `end_percent_1` | `FLOAT` | 0.0 to 1.0 |
| Optional | `switch_2` | `COMBO` | Dropdown |
| Optional | `controlnet_2` | `COMBO` | Dropdown |
| Optional | `controlnet_strength_2` | `FLOAT` | -10.0 to 10.0 |
| Optional | `start_percent_2` | `FLOAT` | 0.0 to 1.0 |
| Optional | `end_percent_2` | `FLOAT` | 0.0 to 1.0 |
| Optional | `switch_3` | `COMBO` | Dropdown |
| Optional | `controlnet_3` | `COMBO` | Dropdown |
| Optional | `controlnet_strength_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `start_percent_3` | `FLOAT` | 0.0 to 1.0 |
| Optional | `end_percent_3` | `FLOAT` | 0.0 to 1.0 |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `CONTROLNET_STACK` | `CONTROL_NET_STACK` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-69"></a>

### ⌨️ CR Load Animation Frames

Workflow ID `CR Load Animation Frames` · Menu `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Load Animation Frames · wiring diagram](../docs-cn/art/node-069.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_sequence_folder` | `COMBO` | Dropdown |
| Required | `start_index` | `INT` | 1 to 10000 |
| Required | `max_frames` | `INT` | 1 to 10000 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-70"></a>

### ⌨️ CR Load Flow Frames

Workflow ID `CR Load Flow Frames` · Menu `🧩 Comfyroll Studio/🎥 Animation/⌨️ IO`

![⌨️ CR Load Flow Frames · wiring diagram](../docs-cn/art/node-070.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_folder` | `COMBO` | Dropdown |
| Required | `sort_by` | `COMBO` | Dropdown |
| Required | `current_frame` | `INT` | Connected input |
| Required | `skip_start_frames` | `INT` | 0 to 10000 |
| Optional | `input_path` | `STRING` | Text |
| Optional | `file_pattern` | `STRING` | Text |
| Output 1 | `current_image` | `IMAGE` | Image batch |
| Output 2 | `previous_image` | `IMAGE` | Image batch |
| Output 3 | `current_frame` | `INT` | Integer |
| Output 4 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)
