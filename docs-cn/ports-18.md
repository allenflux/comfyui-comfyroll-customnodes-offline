# Comfyroll Custom Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-17.md)　·　[下一页](ports-19.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CR Latent Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Latent Input Switch · 接线图](art/node-171.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `latent1` | `LATENT` | 潜空间样本 |
| 可选 | `latent2` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-172"></a>

### 🔀 CR Model Input Switch

工作流标识 `CR Model Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Model Input Switch · 接线图](art/node-172.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `model1` | `MODEL` | 扩散模型 |
| 可选 | `model2` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-173"></a>

### 🔀 CR Switch Model and CLIP

工作流标识 `CR Switch Model and CLIP`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Switch Model and CLIP · 接线图](art/node-173.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `clip1` | `CLIP` | 文本编码器 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `clip2` | `CLIP` | 文本编码器 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-174"></a>

### 🔀 CR Text Input Switch

工作流标识 `CR Text Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Text Input Switch · 接线图](art/node-174.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `text1` | `STRING` | 接线输入 |
| 可选 | `text2` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-175"></a>

### 🔀 CR Text Input Switch (4 way)

工作流标识 `CR Text Input Switch (4 way)`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR Text Input Switch (4 way) · 接线图](art/node-175.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 4 |
| 可选 | `text1` | `STRING` | 接线输入 |
| 可选 | `text2` | `STRING` | 接线输入 |
| 可选 | `text3` | `STRING` | 接线输入 |
| 可选 | `text4` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-176"></a>

### 🔀 CR VAE Input Switch

工作流标识 `CR VAE Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

![🔀 CR VAE Input Switch · 接线图](art/node-176.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `VAE1` | `VAE` | 接线输入 |
| 可选 | `VAE2` | `VAE` | 接线输入 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-177"></a>

### 🔂 CR Batch Process Switch

工作流标识 `CR Batch Process Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Batch Process Switch · 接线图](art/node-177.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `COMBO` | 下拉选项 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `image_batch` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-178"></a>

### 🔂 CR Hires Fix Process Switch

工作流标识 `CR Hires Fix Process Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Hires Fix Process Switch · 接线图](art/node-178.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `COMBO` | 下拉选项 |
| 可选 | `latent_upscale` | `LATENT` | 潜空间样本 |
| 可选 | `image_upscale` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-179"></a>

### 🔂 CR Img2Img Process Switch

工作流标识 `CR Img2Img Process Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔂 Process`

![🔂 CR Img2Img Process Switch · 接线图](art/node-179.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `COMBO` | 下拉选项 |
| 可选 | `txt2img` | `LATENT` | 潜空间样本 |
| 可选 | `img2img` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-180"></a>

### 🔢 CR Index

工作流标识 `CR Index`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔢 Index`

![🔢 CR Index · 接线图](art/node-180.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 0 ～ 10000 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-17.md)　·　[下一页](ports-19.md)
