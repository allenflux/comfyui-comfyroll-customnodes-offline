# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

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

```mermaid
flowchart LR
    N["CR Apply Model Merge"]
    A["model_stack · MODEL_STACK<br/>merge_method · COMBO<br/>normalise_ratios · COMBO<br/>weight_factor · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>model_mix_info · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Model Merge Stack"]
    A["switch_1 · COMBO<br/>ckpt_name1 · COMBO<br/>model_ratio1 · FLOAT<br/>clip_ratio1 · FLOAT<br/>另有 8 项"] -->|必填| N
    B["model_stack · MODEL_STACK"] -->|可选| N
    N -->|输出| Z["MODEL_STACK<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR SDXL Base Prompt Encoder"]
    A["base_clip · CLIP<br/>pos_g · STRING<br/>pos_l · STRING<br/>neg_g · STRING<br/>另有 8 项"] -->|必填| N
    N -->|输出| Z["base_positive · CONDITIONING<br/>base_negative · CONDITIONING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR SDXL Prompt Mix Presets"]
    B["prompt_positive · STRING<br/>prompt_negative · STRING<br/>style_positive · STRING<br/>style_negative · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["pos_g · STRING<br/>pos_l · STRING<br/>pos_r · STRING<br/>neg_g · STRING<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR SDXL Style Text"]
    A["positive_style · STRING<br/>negative_style · STRING"] -->|必填| N
    N -->|输出| Z["positive_prompt_text_l · STRING<br/>negative_prompt_text_l · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Pipe Switch"]
    A["Input · INT<br/>pipe1 · PIPE_LINE<br/>pipe2 · PIPE_LINE"] -->|必填| N
    N -->|输出| Z["PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Module Input"]
    A["pipe · PIPE_LINE"] -->|必填| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>model · MODEL<br/>pos · CONDITIONING<br/>neg · CONDITIONING<br/>另有 7 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Module Output"]
    A["pipe · PIPE_LINE"] -->|必填| N
    B["model · MODEL<br/>pos · CONDITIONING<br/>neg · CONDITIONING<br/>latent · LATENT<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Module Pipe Loader"]
    B["model · MODEL<br/>pos · CONDITIONING<br/>neg · CONDITIONING<br/>latent · LATENT<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR 8 Channel In"]
    B["pipe · *<br/>ch1 · *<br/>ch2 · *<br/>ch3 · *<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["pipe · PIPE_LINE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
