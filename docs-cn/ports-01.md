# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Apply Model Merge`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge`

![⛏️ CR Apply Model Merge · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_stack` | `MODEL_STACK` | — |
| 必填 | `merge_method` | `COMBO` | 下拉选项 |
| 必填 | `normalise_ratios` | `COMBO` | 下拉选项 |
| 必填 | `weight_factor` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `model_mix_info` | `STRING` | 文本 |
| 输出 4 | `show_help` | `STRING` | 文本 |

<a name="node-2"></a>

### ⛏️ CR Model Merge Stack

工作流标识 `CR Model Merge Stack`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge`

![⛏️ CR Model Merge Stack · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `switch_1` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name1` | `COMBO` | 下拉选项 |
| 必填 | `model_ratio1` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `clip_ratio1` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `switch_2` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name2` | `COMBO` | 下拉选项 |
| 必填 | `model_ratio2` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `clip_ratio2` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `switch_3` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name3` | `COMBO` | 下拉选项 |
| 必填 | `model_ratio3` | `FLOAT` | -100.0 ～ 100.0 |
| 必填 | `clip_ratio3` | `FLOAT` | -100.0 ～ 100.0 |
| 可选 | `model_stack` | `MODEL_STACK` | — |
| 输出 1 | `MODEL_STACK` | `MODEL_STACK` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-3"></a>

### 🌟 CR SDXL Base Prompt Encoder

工作流标识 `CR SDXL Base Prompt Encoder`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Base Prompt Encoder · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_clip` | `CLIP` | 文本编码器 |
| 必填 | `pos_g` | `STRING` | 文本 |
| 必填 | `pos_l` | `STRING` | 文本 |
| 必填 | `neg_g` | `STRING` | 文本 |
| 必填 | `neg_l` | `STRING` | 文本 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `base_width` | `INT` | 0 ～ 16384 |
| 必填 | `base_height` | `INT` | 0 ～ 16384 |
| 必填 | `crop_w` | `INT` | 0 ～ 16384 |
| 必填 | `crop_h` | `INT` | 0 ～ 16384 |
| 必填 | `target_width` | `INT` | 0 ～ 16384 |
| 必填 | `target_height` | `INT` | 0 ～ 16384 |
| 输出 1 | `base_positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `base_negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-4"></a>

### 🌟 CR SDXL Prompt Mix Presets

工作流标识 `CR SDXL Prompt Mix Presets`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Prompt Mix Presets · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `prompt_positive` | `STRING` | 文本 |
| 可选 | `prompt_negative` | `STRING` | 文本 |
| 可选 | `style_positive` | `STRING` | 文本 |
| 可选 | `style_negative` | `STRING` | 文本 |
| 可选 | `preset` | `COMBO` | 下拉选项 |
| 输出 1 | `pos_g` | `STRING` | 文本 |
| 输出 2 | `pos_l` | `STRING` | 文本 |
| 输出 3 | `pos_r` | `STRING` | 文本 |
| 输出 4 | `neg_g` | `STRING` | 文本 |
| 输出 5 | `neg_l` | `STRING` | 文本 |
| 输出 6 | `neg_r` | `STRING` | 文本 |
| 输出 7 | `show_help` | `STRING` | 文本 |

<a name="node-5"></a>

### 🌟 CR SDXL Style Text

工作流标识 `CR SDXL Style Text`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🌟 SDXL`

![🌟 CR SDXL Style Text · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive_style` | `STRING` | 文本 |
| 必填 | `negative_style` | `STRING` | 文本 |
| 输出 1 | `positive_prompt_text_l` | `STRING` | 文本 |
| 输出 2 | `negative_prompt_text_l` | `STRING` | 文本 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-6"></a>

### 🔀️ CR Pipe Switch

工作流标识 `CR Pipe Switch`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe`

![🔀️ CR Pipe Switch · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 必填 | `pipe1` | `PIPE_LINE` | — |
| 必填 | `pipe2` | `PIPE_LINE` | — |
| 输出 1 | `PIPE_LINE` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-7"></a>

### ✈️ CR Module Input

工作流标识 `CR Module Input`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Input · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `model` | `MODEL` | 扩散模型 |
| 输出 3 | `pos` | `CONDITIONING` | 条件数据 |
| 输出 4 | `neg` | `CONDITIONING` | 条件数据 |
| 输出 5 | `latent` | `LATENT` | 潜空间样本 |
| 输出 6 | `vae` | `VAE` | 图像编解码器 |
| 输出 7 | `clip` | `CLIP` | 文本编码器 |
| 输出 8 | `controlnet` | `CONTROL_NET` | 控制网络 |
| 输出 9 | `image` | `IMAGE` | 图像批次 |
| 输出 10 | `seed` | `INT` | 整数 |
| 输出 11 | `show_help` | `STRING` | 文本 |

<a name="node-8"></a>

### ✈️ CR Module Output

工作流标识 `CR Module Output`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Output · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pipe` | `PIPE_LINE` | — |
| 可选 | `model` | `MODEL` | 扩散模型 |
| 可选 | `pos` | `CONDITIONING` | 条件数据 |
| 可选 | `neg` | `CONDITIONING` | 条件数据 |
| 可选 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `controlnet` | `CONTROL_NET` | 控制网络 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-9"></a>

### ✈️ CR Module Pipe Loader

工作流标识 `CR Module Pipe Loader`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module`

![✈️ CR Module Pipe Loader · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `model` | `MODEL` | 扩散模型 |
| 可选 | `pos` | `CONDITIONING` | 条件数据 |
| 可选 | `neg` | `CONDITIONING` | 条件数据 |
| 可选 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `controlnet` | `CONTROL_NET` | 控制网络 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-10"></a>

### 🚌 CR 8 Channel In

工作流标识 `CR 8 Channel In`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus`

![🚌 CR 8 Channel In · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `pipe` | `*` | 通配类型 |
| 可选 | `ch1` | `*` | 通配类型 |
| 可选 | `ch2` | `*` | 通配类型 |
| 可选 | `ch3` | `*` | 通配类型 |
| 可选 | `ch4` | `*` | 通配类型 |
| 可选 | `ch5` | `*` | 通配类型 |
| 可选 | `ch6` | `*` | 通配类型 |
| 可选 | `ch7` | `*` | 通配类型 |
| 可选 | `ch8` | `*` | 通配类型 |
| 输出 1 | `pipe` | `PIPE_LINE` | — |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
