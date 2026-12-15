# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⛏️ CR Apply Model Merge](#node-1) | `CR Apply Model Merge` | 4 / 0 | `MODEL` · `CLIP` · `STRING` |
| [⛏️ CR Model Merge Stack](#node-2) | `CR Model Merge Stack` | 12 / 1 | `MODEL_STACK` · `STRING` |
| [🌟 CR SDXL Base Prompt Encoder](#node-3) | `CR SDXL Base Prompt Encoder` | 12 / 0 | `CONDITIONING` · `STRING` |
| [🌟 CR SDXL Prompt Mix Presets](#node-4) | `CR SDXL Prompt Mix Presets` | 0 / 5 | `STRING` |
| [🌟 CR SDXL Style Text](#node-5) | `CR SDXL Style Text` | 2 / 0 | `STRING` |
| [🔀️ CR Pipe Switch](#node-6) | `CR Pipe Switch` | 3 / 0 | `PIPE_LINE` · `STRING` |
| [✈️ CR Module Input](#node-7) | `CR Module Input` | 1 / 0 | `PIPE_LINE` · `MODEL` · `CONDITIONING` … |
| [✈️ CR Module Output](#node-8) | `CR Module Output` | 1 / 9 | `PIPE_LINE` · `STRING` |
| [✈️ CR Module Pipe Loader](#node-9) | `CR Module Pipe Loader` | 0 / 9 | `PIPE_LINE` · `STRING` |
| [🚌 CR 8 Channel In](#node-10) | `CR 8 Channel In` | 0 / 9 | `PIPE_LINE` · `STRING` |

<a name="node-1"></a>

### ⛏️ CR Apply Model Merge

Workflow ID `CR Apply Model Merge` · Menu `🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge`

![⛏️ CR Apply Model Merge · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_stack` | `MODEL_STACK` | — |
| Required | `merge_method` | `COMBO` | Dropdown |
| Required | `normalise_ratios` | `COMBO` | Dropdown |
| Required | `weight_factor` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `model_mix_info` | `STRING` | Text |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-2"></a>

### ⛏️ CR Model Merge Stack

Workflow ID `CR Model Merge Stack` · Menu `🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge`

![⛏️ CR Model Merge Stack · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `switch_1` | `COMBO` | Dropdown |
| Required | `ckpt_name1` | `COMBO` | Dropdown |
| Required | `model_ratio1` | `FLOAT` | -100.0 to 100.0 |
| Required | `clip_ratio1` | `FLOAT` | -100.0 to 100.0 |
| Required | `switch_2` | `COMBO` | Dropdown |
| Required | `ckpt_name2` | `COMBO` | Dropdown |
| Required | `model_ratio2` | `FLOAT` | -100.0 to 100.0 |
| Required | `clip_ratio2` | `FLOAT` | -100.0 to 100.0 |
| Required | `switch_3` | `COMBO` | Dropdown |
| Required | `ckpt_name3` | `COMBO` | Dropdown |
| Required | `model_ratio3` | `FLOAT` | -100.0 to 100.0 |
| Required | `clip_ratio3` | `FLOAT` | -100.0 to 100.0 |
| Optional | `model_stack` | `MODEL_STACK` | — |
| Output 1 | `MODEL_STACK` | `MODEL_STACK` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-3"></a>

### 🌟 CR SDXL Base Prompt Encoder

Workflow ID `CR SDXL Base Prompt Encoder` · Menu `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Base Prompt Encoder · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_clip` | `CLIP` | Text encoder |
| Required | `pos_g` | `STRING` | Text |
| Required | `pos_l` | `STRING` | Text |
| Required | `neg_g` | `STRING` | Text |
| Required | `neg_l` | `STRING` | Text |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `base_width` | `INT` | 0 to 16384 |
| Required | `base_height` | `INT` | 0 to 16384 |
| Required | `crop_w` | `INT` | 0 to 16384 |
| Required | `crop_h` | `INT` | 0 to 16384 |
| Required | `target_width` | `INT` | 0 to 16384 |
| Required | `target_height` | `INT` | 0 to 16384 |
| Output 1 | `base_positive` | `CONDITIONING` | Conditioning |
| Output 2 | `base_negative` | `CONDITIONING` | Conditioning |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-4"></a>

### 🌟 CR SDXL Prompt Mix Presets

Workflow ID `CR SDXL Prompt Mix Presets` · Menu `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Prompt Mix Presets · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `prompt_positive` | `STRING` | Text |
| Optional | `prompt_negative` | `STRING` | Text |
| Optional | `style_positive` | `STRING` | Text |
| Optional | `style_negative` | `STRING` | Text |
| Optional | `preset` | `COMBO` | Dropdown |
| Output 1 | `pos_g` | `STRING` | Text |
| Output 2 | `pos_l` | `STRING` | Text |
| Output 3 | `pos_r` | `STRING` | Text |
| Output 4 | `neg_g` | `STRING` | Text |
| Output 5 | `neg_l` | `STRING` | Text |
| Output 6 | `neg_r` | `STRING` | Text |
| Output 7 | `show_help` | `STRING` | Text |

<a name="node-5"></a>

### 🌟 CR SDXL Style Text

Workflow ID `CR SDXL Style Text` · Menu `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Style Text · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive_style` | `STRING` | Text |
| Required | `negative_style` | `STRING` | Text |
| Output 1 | `positive_prompt_text_l` | `STRING` | Text |
| Output 2 | `negative_prompt_text_l` | `STRING` | Text |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-6"></a>

### 🔀️ CR Pipe Switch

Workflow ID `CR Pipe Switch` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe`

![🔀️ CR Pipe Switch · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Required | `pipe1` | `PIPE_LINE` | — |
| Required | `pipe2` | `PIPE_LINE` | — |
| Output 1 | `PIPE_LINE` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-7"></a>

### ✈️ CR Module Input

Workflow ID `CR Module Input` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Input · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `model` | `MODEL` | Diffusion model |
| Output 3 | `pos` | `CONDITIONING` | Conditioning |
| Output 4 | `neg` | `CONDITIONING` | Conditioning |
| Output 5 | `latent` | `LATENT` | Latent samples |
| Output 6 | `vae` | `VAE` | VAE |
| Output 7 | `clip` | `CLIP` | Text encoder |
| Output 8 | `controlnet` | `CONTROL_NET` | ControlNet |
| Output 9 | `image` | `IMAGE` | Image batch |
| Output 10 | `seed` | `INT` | Integer |
| Output 11 | `show_help` | `STRING` | Text |

<a name="node-8"></a>

### ✈️ CR Module Output

Workflow ID `CR Module Output` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Output · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Optional | `model` | `MODEL` | Diffusion model |
| Optional | `pos` | `CONDITIONING` | Conditioning |
| Optional | `neg` | `CONDITIONING` | Conditioning |
| Optional | `latent` | `LATENT` | Latent samples |
| Optional | `vae` | `VAE` | VAE |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `controlnet` | `CONTROL_NET` | ControlNet |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-9"></a>

### ✈️ CR Module Pipe Loader

Workflow ID `CR Module Pipe Loader` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Pipe Loader · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `model` | `MODEL` | Diffusion model |
| Optional | `pos` | `CONDITIONING` | Conditioning |
| Optional | `neg` | `CONDITIONING` | Conditioning |
| Optional | `latent` | `LATENT` | Latent samples |
| Optional | `vae` | `VAE` | VAE |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `controlnet` | `CONTROL_NET` | ControlNet |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-10"></a>

### 🚌 CR 8 Channel In

Workflow ID `CR 8 Channel In` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

![🚌 CR 8 Channel In · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `pipe` | `*` | Wildcard |
| Optional | `ch1` | `*` | Wildcard |
| Optional | `ch2` | `*` | Wildcard |
| Optional | `ch3` | `*` | Wildcard |
| Optional | `ch4` | `*` | Wildcard |
| Optional | `ch5` | `*` | Wildcard |
| Optional | `ch6` | `*` | Wildcard |
| Optional | `ch7` | `*` | Wildcard |
| Optional | `ch8` | `*` | Wildcard |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Next](ports-02.md)
