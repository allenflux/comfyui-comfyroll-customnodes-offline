# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-17.md) · [Next](ports-19.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔀 CR Latent Input Switch](#node-171) | `CR Latent Input Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔀 CR Model Input Switch](#node-172) | `CR Model Input Switch` | 1 / 2 | `MODEL` · `STRING` |
| [🔀 CR Switch Model and CLIP](#node-173) | `CR Switch Model and CLIP` | 5 / 0 | `MODEL` · `CLIP` · `STRING` |
| [🔀 CR Text Input Switch](#node-174) | `CR Text Input Switch` | 1 / 2 | `STRING` |
| [🔀 CR Text Input Switch (4 way)](#node-175) | `CR Text Input Switch (4 way)` | 1 / 4 | `STRING` |
| [🔀 CR VAE Input Switch](#node-176) | `CR VAE Input Switch` | 1 / 2 | `VAE` · `STRING` |
| [🔂 CR Batch Process Switch](#node-177) | `CR Batch Process Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔂 CR Hires Fix Process Switch](#node-178) | `CR Hires Fix Process Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔂 CR Img2Img Process Switch](#node-179) | `CR Img2Img Process Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔢 CR Index](#node-180) | `CR Index` | 2 / 0 | `INT` · `STRING` |

<a name="node-171"></a>

### 🔀 CR Latent Input Switch

Workflow ID `CR Latent Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Latent Input Switch · wiring diagram](../docs-cn/art/node-171.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `latent1` | `LATENT` | Latent samples |
| Optional | `latent2` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-172"></a>

### 🔀 CR Model Input Switch

Workflow ID `CR Model Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Model Input Switch · wiring diagram](../docs-cn/art/node-172.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `model1` | `MODEL` | Diffusion model |
| Optional | `model2` | `MODEL` | Diffusion model |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-173"></a>

### 🔀 CR Switch Model and CLIP

Workflow ID `CR Switch Model and CLIP` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Switch Model and CLIP · wiring diagram](../docs-cn/art/node-173.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Required | `model1` | `MODEL` | Diffusion model |
| Required | `clip1` | `CLIP` | Text encoder |
| Required | `model2` | `MODEL` | Diffusion model |
| Required | `clip2` | `CLIP` | Text encoder |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `show_help` | `STRING` | Text |

<a name="node-174"></a>

### 🔀 CR Text Input Switch

Workflow ID `CR Text Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Text Input Switch · wiring diagram](../docs-cn/art/node-174.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `text1` | `STRING` | Connected input |
| Optional | `text2` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-175"></a>

### 🔀 CR Text Input Switch (4 way)

Workflow ID `CR Text Input Switch (4 way)` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Text Input Switch (4 way) · wiring diagram](../docs-cn/art/node-175.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 4 |
| Optional | `text1` | `STRING` | Connected input |
| Optional | `text2` | `STRING` | Connected input |
| Optional | `text3` | `STRING` | Connected input |
| Optional | `text4` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-176"></a>

### 🔀 CR VAE Input Switch

Workflow ID `CR VAE Input Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR VAE Input Switch · wiring diagram](../docs-cn/art/node-176.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `INT` | 1 to 2 |
| Optional | `VAE1` | `VAE` | Connected input |
| Optional | `VAE2` | `VAE` | Connected input |
| Output 1 | `VAE` | `VAE` | VAE |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-177"></a>

### 🔂 CR Batch Process Switch

Workflow ID `CR Batch Process Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Batch Process Switch · wiring diagram](../docs-cn/art/node-177.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `COMBO` | Dropdown |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `image_batch` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-178"></a>

### 🔂 CR Hires Fix Process Switch

Workflow ID `CR Hires Fix Process Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Hires Fix Process Switch · wiring diagram](../docs-cn/art/node-178.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `COMBO` | Dropdown |
| Optional | `latent_upscale` | `LATENT` | Latent samples |
| Optional | `image_upscale` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-179"></a>

### 🔂 CR Img2Img Process Switch

Workflow ID `CR Img2Img Process Switch` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Img2Img Process Switch · wiring diagram](../docs-cn/art/node-179.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Input` | `COMBO` | Dropdown |
| Optional | `txt2img` | `LATENT` | Latent samples |
| Optional | `img2img` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-180"></a>

### 🔢 CR Index

Workflow ID `CR Index` · Menu `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Index · wiring diagram](../docs-cn/art/node-180.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | 0 to 10000 |
| Required | `print_to_console` | `COMBO` | Dropdown |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-17.md) · [Next](ports-19.md)
