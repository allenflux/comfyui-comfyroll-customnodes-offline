# ComfyUI\_Comfyroll\_CustomNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-16.md)　·　[下一页](ports-18.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🎲 CR Random RGB Gradient](#node-161) | `CR Random RGB Gradient` | 2 / 0 | `STRING` |
| [⚙️ CR Set Switch From String](#node-162) | `CR Set Switch From String` | 1 / 4 | `INT` · `STRING` |
| [⚙️ CR Set Value On Binary](#node-163) | `CR Set Value On Binary` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value On Boolean](#node-164) | `CR Set Value On Boolean` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value on String](#node-165) | `CR Set Value on String` | 1 / 3 | `*` · `BOOLEAN` · `STRING` |
| [🔀 CR Clip Input Switch](#node-166) | `CR Clip Input Switch` | 1 / 2 | `CLIP` · `STRING` |
| [🔀 CR Conditioning Input Switch](#node-167) | `CR Conditioning Input Switch` | 1 / 2 | `CONDITIONING` · `STRING` |
| [🔀 CR ControlNet Input Switch](#node-168) | `CR ControlNet Input Switch` | 3 / 2 | `CONTROL_NET` · `STRING` |
| [🔀 CR Image Input Switch](#node-169) | `CR Image Input Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔀 CR Image Input Switch (4 way)](#node-170) | `CR Image Input Switch (4 way)` | 1 / 4 | `IMAGE` · `STRING` |

<a name="node-161"></a>

### 🎲 CR Random RGB Gradient

工作流标识 `CR Random RGB Gradient`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🎲 Random`

```mermaid
flowchart LR
    N["CR Random RGB Gradient"]
    A["seed · INT<br/>rows · INT"] -->|必填| N
    N -->|输出| Z["multiline_text · STRING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `rows` | `INT` | 1 ～ 2048 |
| 输出 1 | `multiline_text` | `STRING` | 文本 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-162"></a>

### ⚙️ CR Set Switch From String

工作流标识 `CR Set Switch From String`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

```mermaid
flowchart LR
    N["CR Set Switch From String"]
    A["text · STRING"] -->|必填| N
    B["switch_1 · STRING<br/>switch_2 · STRING<br/>switch_3 · STRING<br/>switch_4 · STRING"] -->|可选| N
    N -->|输出| Z["switch · INT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 可选 | `switch_1` | `STRING` | 文本 |
| 可选 | `switch_2` | `STRING` | 文本 |
| 可选 | `switch_3` | `STRING` | 文本 |
| 可选 | `switch_4` | `STRING` | 文本 |
| 输出 1 | `switch` | `INT` | 整数 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-163"></a>

### ⚙️ CR Set Value On Binary

工作流标识 `CR Set Value On Binary`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

```mermaid
flowchart LR
    N["CR Set Value On Binary"]
    A["binary · INT<br/>value_if_1 · FLOAT<br/>value_if_0 · FLOAT"] -->|必填| N
    N -->|输出| Z["INT<br/>FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `binary` | `INT` | 接线输入 |
| 必填 | `value_if_1` | `FLOAT` | 浮点数 |
| 必填 | `value_if_0` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-164"></a>

### ⚙️ CR Set Value On Boolean

工作流标识 `CR Set Value On Boolean`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

```mermaid
flowchart LR
    N["CR Set Value On Boolean"]
    A["boolean · BOOLEAN<br/>value_if_true · FLOAT<br/>value_if_false · FLOAT"] -->|必填| N
    N -->|输出| Z["INT<br/>FLOAT<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 接线输入 |
| 必填 | `value_if_true` | `FLOAT` | 浮点数 |
| 必填 | `value_if_false` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-165"></a>

### ⚙️ CR Set Value on String

工作流标识 `CR Set Value on String`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional`

```mermaid
flowchart LR
    N["CR Set Value on String"]
    A["text · STRING"] -->|必填| N
    B["test_string · STRING<br/>value_if_true · STRING<br/>value_if_false · STRING"] -->|可选| N
    N -->|输出| Z["STRING · *<br/>BOOLEAN<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 可选 | `test_string` | `STRING` | 文本 |
| 可选 | `value_if_true` | `STRING` | 文本 |
| 可选 | `value_if_false` | `STRING` | 文本 |
| 输出 1 | `STRING` | `*` | 通配类型 |
| 输出 2 | `BOOLEAN` | `BOOLEAN` | 布尔值 |
| 输出 3 | `show_help` | `STRING` | 文本 |

<a name="node-166"></a>

### 🔀 CR Clip Input Switch

工作流标识 `CR Clip Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

```mermaid
flowchart LR
    N["CR Clip Input Switch"]
    A["Input · INT"] -->|必填| N
    B["clip1 · CLIP<br/>clip2 · CLIP"] -->|可选| N
    N -->|输出| Z["CLIP<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `clip1` | `CLIP` | 文本编码器 |
| 可选 | `clip2` | `CLIP` | 文本编码器 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-167"></a>

### 🔀 CR Conditioning Input Switch

工作流标识 `CR Conditioning Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

```mermaid
flowchart LR
    N["CR Conditioning Input Switch"]
    A["Input · INT"] -->|必填| N
    B["conditioning1 · CONDITIONING<br/>conditioning2 · CONDITIONING"] -->|可选| N
    N -->|输出| Z["CONDITIONING<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `conditioning1` | `CONDITIONING` | 条件数据 |
| 可选 | `conditioning2` | `CONDITIONING` | 条件数据 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-168"></a>

### 🔀 CR ControlNet Input Switch

工作流标识 `CR ControlNet Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

```mermaid
flowchart LR
    N["CR ControlNet Input Switch"]
    A["Input · INT<br/>control_net1 · CONTROL_NET<br/>control_net2 · CONTROL_NET"] -->|必填| N
    B["control_net1 · CONTROL_NET<br/>control_net2 · CONTROL_NET"] -->|可选| N
    N -->|输出| Z["CONTROL_NET<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 必填 | `control_net1` | `CONTROL_NET` | 控制网络 |
| 必填 | `control_net2` | `CONTROL_NET` | 控制网络 |
| 可选 | `control_net1` | `CONTROL_NET` | 控制网络 |
| 可选 | `control_net2` | `CONTROL_NET` | 控制网络 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-169"></a>

### 🔀 CR Image Input Switch

工作流标识 `CR Image Input Switch`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

```mermaid
flowchart LR
    N["CR Image Input Switch"]
    A["Input · INT"] -->|必填| N
    B["image1 · IMAGE<br/>image2 · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 2 |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

<a name="node-170"></a>

### 🔀 CR Image Input Switch (4 way)

工作流标识 `CR Image Input Switch (4 way)`　·　菜单 `🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic`

```mermaid
flowchart LR
    N["CR Image Input Switch (4 way)"]
    A["Input · INT"] -->|必填| N
    B["image1 · IMAGE<br/>image2 · IMAGE<br/>image3 · IMAGE<br/>image4 · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>show_help · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Input` | `INT` | 1 ～ 4 |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `image3` | `IMAGE` | 图像批次 |
| 可选 | `image4` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `show_help` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-16.md)　·　[下一页](ports-18.md)
