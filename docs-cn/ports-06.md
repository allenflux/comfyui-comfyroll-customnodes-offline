# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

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

```mermaid
flowchart LR
    N["CR Latent Batch Size"]
    A["latent · LATENT<br/>batch_size · INT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `batch_size` | `INT` | 1 ～ 999 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-52"></a>

### ⚙️ CR Prompt Text

工作流标识 `CR Prompt Text`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

```mermaid
flowchart LR
    N["CR Prompt Text"]
    A["prompt · STRING"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-53"></a>

### ⚙️ CR VAE Decode

工作流标识 `CR VAE Decode`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

```mermaid
flowchart LR
    N["CR VAE Decode"]
    A["samples · LATENT<br/>vae · VAE<br/>tiled · BOOLEAN<br/>circular · BOOLEAN"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Seed"]
    A["seed · INT"] -->|必填| N
    N -->|输出| Z["seed · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-55"></a>

### 💾 CR Image Output

工作流标识 `CR Image Output`　·　菜单 `🧩 Comfyroll Studio/✨ Essential/📦 Core`

```mermaid
flowchart LR
    N["CR Image Output"]
    A["images · IMAGE<br/>output_type · COMBO<br/>filename_prefix · STRING<br/>prefix_presets · COMBO<br/>另有 1 项"] -->|必填| N
    B["trigger · BOOLEAN"] -->|可选| N
    N -->|输出| Z["trigger · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Select Model"]
    A["ckpt_name1 · COMBO<br/>ckpt_name2 · COMBO<br/>ckpt_name3 · COMBO<br/>ckpt_name4 · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>VAE<br/>ckpt_name · STRING<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Apply Multi Upscale"]
    A["image · IMAGE<br/>resampling_method · COMBO<br/>supersample · COMBO<br/>rounding_modulus · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Multi Upscale Stack"]
    A["switch_1 · COMBO<br/>upscale_model_1 · COMBO<br/>rescale_factor_1 · FLOAT<br/>switch_2 · COMBO<br/>另有 5 项"] -->|必填| N
    B["upscale_stack · UPSCALE_STACK"] -->|可选| N
    N -->|输出| Z["UPSCALE_STACK<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Upscale Image"]
    A["image · IMAGE<br/>upscale_model · COMBO<br/>mode · COMBO<br/>rescale_factor · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CR Aspect Ratio"]
    A["width · INT<br/>height · INT<br/>aspect_ratio · COMBO<br/>swap_dimensions · COMBO<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT<br/>upscale_factor · FLOAT<br/>prescale_factor · FLOAT<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
