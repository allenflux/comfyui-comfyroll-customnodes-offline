# Comfyroll Custom Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🚌 CR 8 Channel Out](#node-11) | `CR 8 Channel Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🚌 CR Data Bus In](#node-12) | `CR Data Bus In` | 0 / 5 | `PIPE_LINE` · `STRING` |
| [🚌 CR Data Bus Out](#node-13) | `CR Data Bus Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🛩 CR Image Pipe In](#node-14) | `CR Image Pipe In` | 0 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Edit](#node-15) | `CR Image Pipe Edit` | 1 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Out](#node-16) | `CR Image Pipe Out` | 1 / 0 | `PIPE_LINE` · `IMAGE` · `INT` … |
| [CR Aspect Ratio SDXL (Legacy)](#node-17) | `CR Aspect Ratio SDXL` | 7 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR Image Size (Legacy)](#node-18) | `CR Image Size` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR SDXL Prompt Mixer (Legacy)](#node-19) | `CR SDXL Prompt Mixer` | 0 / 5 | `STRING` |
| [CR Seed to Int (Legacy)](#node-20) | `CR Seed to Int` | 1 / 0 | `INT` · `STRING` |

<a name="node-11"></a>

### 🚌 CR 8 Channel Out

Workflow ID `CR 8 Channel Out` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

![🚌 CR 8 Channel Out · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `ch1` | `*` | Wildcard |
| Output 3 | `ch2` | `*` | Wildcard |
| Output 4 | `ch3` | `*` | Wildcard |
| Output 5 | `ch4` | `*` | Wildcard |
| Output 6 | `ch5` | `*` | Wildcard |
| Output 7 | `ch6` | `*` | Wildcard |
| Output 8 | `ch7` | `*` | Wildcard |
| Output 9 | `ch8` | `*` | Wildcard |
| Output 10 | `show_help` | `STRING` | Text |

<a name="node-12"></a>

### 🚌 CR Data Bus In

Workflow ID `CR Data Bus In` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

![🚌 CR Data Bus In · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `pipe` | `*` | Wildcard |
| Optional | `any1` | `*` | Wildcard |
| Optional | `any2` | `*` | Wildcard |
| Optional | `any3` | `*` | Wildcard |
| Optional | `any4` | `*` | Wildcard |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-13"></a>

### 🚌 CR Data Bus Out

Workflow ID `CR Data Bus Out` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

![🚌 CR Data Bus Out · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `any1` | `*` | Wildcard |
| Output 3 | `any2` | `*` | Wildcard |
| Output 4 | `any3` | `*` | Wildcard |
| Output 5 | `any4` | `*` | Wildcard |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-14"></a>

### 🛩 CR Image Pipe In

Workflow ID `CR Image Pipe In` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

![🛩 CR Image Pipe In · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `width` | `INT` | 64 to 2048 |
| Optional | `height` | `INT` | 64 to 2048 |
| Optional | `upscale_factor` | `FLOAT` | 1 to 2000 |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-15"></a>

### 🛩️ CR Image Pipe Edit

Workflow ID `CR Image Pipe Edit` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

![🛩️ CR Image Pipe Edit · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `width` | `INT` | Connected input |
| Optional | `height` | `INT` | Connected input |
| Optional | `upscale_factor` | `FLOAT` | Connected input |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `show_help` | `STRING` | Text |

<a name="node-16"></a>

### 🛩️ CR Image Pipe Out

Workflow ID `CR Image Pipe Out` · Menu `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image`

![🛩️ CR Image Pipe Out · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pipe` | `PIPE_LINE` | — |
| Output 1 | `pipe` | `PIPE_LINE` | — |
| Output 2 | `image` | `IMAGE` | Image batch |
| Output 3 | `width` | `INT` | Integer |
| Output 4 | `height` | `INT` | Integer |
| Output 5 | `upscale_factor` | `FLOAT` | Float |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-17"></a>

### CR Aspect Ratio SDXL (Legacy)

Workflow ID `CR Aspect Ratio SDXL` · Menu `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

![CR Aspect Ratio SDXL (Legacy) · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `swap_dimensions` | `COMBO` | Dropdown |
| Required | `upscale_factor1` | `FLOAT` | 1 to 2000 |
| Required | `upscale_factor2` | `FLOAT` | 1 to 2000 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `INT` | `INT` | Integer |
| Output 3 | `FLOAT` | `FLOAT` | Float |
| Output 4 | `FLOAT` | `FLOAT` | Float |
| Output 5 | `INT` | `INT` | Integer |
| Output 6 | `show_help` | `STRING` | Text |

<a name="node-18"></a>

### CR Image Size (Legacy)

Workflow ID `CR Image Size` · Menu `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

![CR Image Size (Legacy) · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `upscale_factor` | `FLOAT` | 1 to 2000 |
| Output 1 | `Width` | `INT` | Integer |
| Output 2 | `Height` | `INT` | Integer |
| Output 3 | `upscale_factor` | `FLOAT` | Float |
| Output 4 | `show_help` | `STRING` | Text |

<a name="node-19"></a>

### CR SDXL Prompt Mixer (Legacy)

Workflow ID `CR SDXL Prompt Mixer` · Menu `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

![CR SDXL Prompt Mixer (Legacy) · wiring diagram](../docs-cn/art/node-019.svg)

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

<a name="node-20"></a>

### CR Seed to Int (Legacy)

Workflow ID `CR Seed to Int` · Menu `🧩 Comfyroll Studio/✨ Essential/💀 Legacy`

![CR Seed to Int (Legacy) · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed` | `SEED` | — |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `show_help` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
