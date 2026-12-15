# Comfyroll Custom Nodes · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge](#group-1) (2)
- [🧩 Comfyroll Studio/✨ Essential/🌟 SDXL](#group-2) (3)
- [🧩 Comfyroll Studio/✨ Essential/🎷 Pipe](#group-3) (1)
- [🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module](#group-4) (3)
- [🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus](#group-5) (4)
- [🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image](#group-6) (3)
- [🧩 Comfyroll Studio/✨ Essential/💀 Legacy](#group-7) (4)
- [🧩 Comfyroll Studio/✨ Essential/💊 LoRA](#group-8) (5)
- [🧩 Comfyroll Studio/✨ Essential/📉 XY Grid](#group-9) (5)
- [🧩 Comfyroll Studio/✨ Essential/📜 List](#group-10) (9)
- [🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO](#group-11) (4)
- [🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils](#group-12) (5)
- [🧩 Comfyroll Studio/✨ Essential/📦 Core](#group-13) (8)
- [🧩 Comfyroll Studio/✨ Essential/🔍 Upscale](#group-14) (3)
- [🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio](#group-15) (6)
- [🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet](#group-16) (3)
- [🧩 Comfyroll Studio/🎥 Animation/⌨️ IO](#group-17) (3)
- [🧩 Comfyroll Studio/🎥 Animation/💀 Legacy](#group-18) (14)
- [🧩 Comfyroll Studio/🎥 Animation/📋 Schedule](#group-19) (7)
- [🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers](#group-20) (8)
- [🧩 Comfyroll Studio/🎥 Animation/📝 Prompt](#group-21) (2)
- [🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate](#group-22) (5)
- [🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils](#group-23) (2)
- [🧩 Comfyroll Studio/👾 Graphics/🌁 Layout](#group-24) (10)
- [🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern](#group-25) (11)
- [🧩 Comfyroll Studio/👾 Graphics/🎨 Filter](#group-26) (3)
- [🧩 Comfyroll Studio/👾 Graphics/📱 Template](#group-27) (6)
- [🧩 Comfyroll Studio/👾 Graphics/🔤 Text](#group-28) (6)
- [🧩 Comfyroll Studio/👾 Graphics/🟣 Shape](#group-29) (3)
- [🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other](#group-30) (7)
- [🧩 Comfyroll Studio/🛠️ Utils/🎲 Random](#group-31) (6)
- [🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional](#group-32) (4)
- [🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic](#group-33) (11)
- [🧩 Comfyroll Studio/🛠️ Utils/🔂 Process](#group-34) (3)
- [🧩 Comfyroll Studio/🛠️ Utils/🔢 Index](#group-35) (5)
- [🧩 Comfyroll Studio/🛠️ Utils/🔤 Text](#group-36) (9)
- [🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion](#group-37) (6)

</details>

<a name="group-1"></a>

### 🧩 Comfyroll Studio/✨ Essential/⛏️ Model Merge

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⛏️ CR Apply Model Merge](ports-01.md#node-1) | `CR Apply Model Merge` | 4 / 0 | `MODEL` · `CLIP` · `STRING` |
| [⛏️ CR Model Merge Stack](ports-01.md#node-2) | `CR Model Merge Stack` | 12 / 1 | `MODEL_STACK` · `STRING` |

<a name="group-2"></a>

### 🧩 Comfyroll Studio/✨ Essential/🌟 SDXL

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🌟 CR SDXL Base Prompt Encoder](ports-01.md#node-3) | `CR SDXL Base Prompt Encoder` | 12 / 0 | `CONDITIONING` · `STRING` |
| [🌟 CR SDXL Prompt Mix Presets](ports-01.md#node-4) | `CR SDXL Prompt Mix Presets` | 0 / 5 | `STRING` |
| [🌟 CR SDXL Style Text](ports-01.md#node-5) | `CR SDXL Style Text` | 2 / 0 | `STRING` |

<a name="group-3"></a>

### 🧩 Comfyroll Studio/✨ Essential/🎷 Pipe

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔀️ CR Pipe Switch](ports-01.md#node-6) | `CR Pipe Switch` | 3 / 0 | `PIPE_LINE` · `STRING` |

<a name="group-4"></a>

### 🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/✈️ Module

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [✈️ CR Module Input](ports-01.md#node-7) | `CR Module Input` | 1 / 0 | `PIPE_LINE` · `MODEL` · `CONDITIONING` … |
| [✈️ CR Module Output](ports-01.md#node-8) | `CR Module Output` | 1 / 9 | `PIPE_LINE` · `STRING` |
| [✈️ CR Module Pipe Loader](ports-01.md#node-9) | `CR Module Pipe Loader` | 0 / 9 | `PIPE_LINE` · `STRING` |

<a name="group-5"></a>

### 🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🚌 Bus

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🚌 CR 8 Channel In](ports-01.md#node-10) | `CR 8 Channel In` | 0 / 9 | `PIPE_LINE` · `STRING` |
| [🚌 CR 8 Channel Out](ports-02.md#node-11) | `CR 8 Channel Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🚌 CR Data Bus In](ports-02.md#node-12) | `CR Data Bus In` | 0 / 5 | `PIPE_LINE` · `STRING` |
| [🚌 CR Data Bus Out](ports-02.md#node-13) | `CR Data Bus Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |

<a name="group-6"></a>

### 🧩 Comfyroll Studio/✨ Essential/🎷 Pipe/🛩️ Image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🛩 CR Image Pipe In](ports-02.md#node-14) | `CR Image Pipe In` | 0 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Edit](ports-02.md#node-15) | `CR Image Pipe Edit` | 1 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Out](ports-02.md#node-16) | `CR Image Pipe Out` | 1 / 0 | `PIPE_LINE` · `IMAGE` · `INT` … |

<a name="group-7"></a>

### 🧩 Comfyroll Studio/✨ Essential/💀 Legacy

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CR Aspect Ratio SDXL (Legacy)](ports-02.md#node-17) | `CR Aspect Ratio SDXL` | 7 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR Image Size (Legacy)](ports-02.md#node-18) | `CR Image Size` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR SDXL Prompt Mixer (Legacy)](ports-02.md#node-19) | `CR SDXL Prompt Mixer` | 0 / 5 | `STRING` |
| [CR Seed to Int (Legacy)](ports-02.md#node-20) | `CR Seed to Int` | 1 / 0 | `INT` · `STRING` |

<a name="group-8"></a>

### 🧩 Comfyroll Studio/✨ Essential/💊 LoRA

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [💊 CR Apply LoRA Stack](ports-03.md#node-21) | `CR Apply LoRA Stack` | 3 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR Load LoRA](ports-03.md#node-22) | `CR Load LoRA` | 6 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR LoRA Stack](ports-03.md#node-23) | `CR LoRA Stack` | 12 / 1 | `LORA_STACK` · `STRING` |
| [💊 CR Random LoRA Stack](ports-03.md#node-24) | `CR Random LoRA Stack` | 18 / 1 | `LORA_STACK` |
| [💊 CR Random Weight LoRA](ports-03.md#node-25) | `CR Random Weight LoRA` | 7 / 1 | `LORA_STACK` |

<a name="group-9"></a>

### 🧩 Comfyroll Studio/✨ Essential/📉 XY Grid

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📉 CR XY From Folder](ports-03.md#node-26) | `CR XY From Folder` | 8 / 1 | `IMAGE` · `BOOLEAN` · `STRING` |
| [📉 CR XY Index](ports-03.md#node-27) | `CR XY Index` | 3 / 0 | `INT` · `STRING` |
| [📉 CR XY Interpolate](ports-03.md#node-28) | `CR XY Interpolate` | 10 / 0 | `FLOAT` · `STRING` · `BOOLEAN` |
| [📉 CR XY List](ports-03.md#node-29) | `CR XY List` | 9 / 0 | `STRING` · `BOOLEAN` |
| [📉 CR XY Save Grid Image](ports-03.md#node-30) | `CR XY Save Grid Image` | 5 / 2 | Output node |

<a name="group-10"></a>

### 🧩 Comfyroll Studio/✨ Essential/📜 List

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📜 CR Binary To Bit List](ports-04.md#node-31) | `CR Binary To Bit List` | 1 / 0 | `STRING` |
| [📜 CR Float Range List](ports-04.md#node-32) | `CR Float Range List` | 9 / 0 | `FLOAT` · `STRING` |
| [📜 CR Integer Range List](ports-04.md#node-33) | `CR Integer Range List` | 5 / 0 | `INT` · `STRING` |
| [📜 CR Load Text List](ports-04.md#node-34) | `CR Load Text List` | 3 / 0 | `STRING` |
| [📜 CR Prompt List](ports-04.md#node-35) | `CR Prompt List` | 5 / 0 | `STRING` |
| [📜 CR Simple List](ports-04.md#node-36) | `CR Simple List` | 1 / 0 | `*` · `STRING` |
| [📜 CR Text Cycler](ports-04.md#node-37) | `CR Text Cycler` | 3 / 0 | `*` · `STRING` |
| [📜 CR Text List](ports-04.md#node-38) | `CR Text List` | 3 / 0 | `STRING` |
| [📜 CR Value Cycler](ports-04.md#node-39) | `CR Value Cycler` | 3 / 0 | `FLOAT` · `INT` · `STRING` |

<a name="group-11"></a>

### 🧩 Comfyroll Studio/✨ Essential/📜 List/⌨️ IO

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⌨️ CR Font File List](ports-04.md#node-40) | `CR Font File List` | 3 / 1 | `*` · `STRING` |
| [⌨️ CR Load GIF As List](ports-05.md#node-41) | `CR Load GIF As List` | 4 / 1 | `IMAGE` · `MASK` · `STRING` |
| [⌨️ CR Load Image List](ports-05.md#node-42) | `CR Load Image List` | 3 / 1 | `IMAGE` · `STRING` |
| [⌨️ CR Load Image List Plus](ports-05.md#node-43) | `CR Load Image List Plus` | 3 / 1 | `IMAGE` · `MASK` · `INT` … |

<a name="group-12"></a>

### 🧩 Comfyroll Studio/✨ Essential/📜 List/🛠️ Utils

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🛠️ CR Batch Images From List](ports-05.md#node-44) | `CR Batch Images From List` | 1 / 0 | `IMAGE` · `STRING` |
| [🛠️ CR Intertwine Lists](ports-05.md#node-45) | `CR Intertwine Lists` | 2 / 0 | `STRING` |
| [🛠️ CR Repeater](ports-05.md#node-46) | `CR Repeater` | 2 / 0 | `*` · `STRING` |
| [🛠️ CR Text List To String](ports-05.md#node-47) | `CR Text List To String` | 1 / 0 | `STRING` |
| [🛠️ CR XY Product](ports-05.md#node-48) | `CR XY Product` | 2 / 0 | `*` · `STRING` |

<a name="group-13"></a>

### 🧩 Comfyroll Studio/✨ Essential/📦 Core

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⚙️ CR Combine Prompt](ports-05.md#node-49) | `CR Combine Prompt` | 0 / 5 | `STRING` |
| [⚙️ CR Conditioning Mixer](ports-05.md#node-50) | `CR Conditioning Mixer` | 4 / 0 | `CONDITIONING` · `STRING` |
| [⚙️ CR Latent Batch Size](ports-06.md#node-51) | `CR Latent Batch Size` | 2 / 0 | `LATENT` |
| [⚙️ CR Prompt Text](ports-06.md#node-52) | `CR Prompt Text` | 1 / 0 | `STRING` |
| [⚙️ CR VAE Decode](ports-06.md#node-53) | `CR VAE Decode` | 4 / 0 | `IMAGE` · `STRING` |
| [🌱 CR Seed](ports-06.md#node-54) | `CR Seed` | 1 / 0 | `INT` · `STRING` |
| [💾 CR Image Output](ports-06.md#node-55) | `CR Image Output` | 5 / 1 | `BOOLEAN` |
| [🔮 CR Select Model](ports-06.md#node-56) | `CR Select Model` | 6 / 0 | `MODEL` · `CLIP` · `VAE` … |

<a name="group-14"></a>

### 🧩 Comfyroll Studio/✨ Essential/🔍 Upscale

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔍 CR Apply Multi Upscale](ports-06.md#node-57) | `CR Apply Multi Upscale` | 5 / 0 | `IMAGE` · `STRING` |
| [🔍 CR Multi Upscale Stack](ports-06.md#node-58) | `CR Multi Upscale Stack` | 9 / 1 | `UPSCALE_STACK` · `STRING` |
| [🔍 CR Upscale Image](ports-06.md#node-59) | `CR Upscale Image` | 8 / 0 | `IMAGE` · `STRING` |

<a name="group-15"></a>

### 🧩 Comfyroll Studio/✨ Essential/🔳 Aspect Ratio

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔳 CR Aspect Ratio](ports-06.md#node-60) | `CR Aspect Ratio` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR Aspect Ratio Banners](ports-07.md#node-61) | `CR Aspect Ratio Banners` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR Aspect Ratio Social Media](ports-07.md#node-62) | `CR Aspect Ratio Social Media` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SD1.5 Aspect Ratio](ports-07.md#node-63) | `CR SD1.5 Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SDXL Aspect Ratio](ports-07.md#node-64) | `CR SDXL Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR\_Aspect Ratio For Print](ports-07.md#node-65) | `CR_Aspect Ratio For Print` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |

<a name="group-16"></a>

### 🧩 Comfyroll Studio/✨ Essential/🕹️ ControlNet

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🕹️ CR Apply ControlNet](ports-07.md#node-66) | `CR Apply ControlNet` | 5 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Apply Multi-ControlNet](ports-07.md#node-67) | `CR Apply Multi-ControlNet` | 4 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Multi-ControlNet Stack](ports-07.md#node-68) | `CR Multi-ControlNet Stack` | 0 / 19 | `CONTROL_NET_STACK` · `STRING` |

<a name="group-17"></a>

### 🧩 Comfyroll Studio/🎥 Animation/⌨️ IO

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⌨️ CR Load Animation Frames](ports-07.md#node-69) | `CR Load Animation Frames` | 3 / 0 | `IMAGE` · `STRING` |
| [⌨️ CR Load Flow Frames](ports-07.md#node-70) | `CR Load Flow Frames` | 4 / 2 | `IMAGE` · `INT` · `STRING` |
| [⌨️ CR Output Flow Frames](ports-08.md#node-71) | `CR Output Flow Frames` | 4 / 2 | Output node |

<a name="group-18"></a>

### 🧩 Comfyroll Studio/🎥 Animation/💀 Legacy

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CR Cycle Images (Legacy)](ports-08.md#node-72) | `CR Cycle Images` | 5 / 0 | `IMAGE` · `STRING` |
| [CR Cycle Images Simple (Legacy)](ports-08.md#node-73) | `CR Cycle Images Simple` | 4 / 6 | `IMAGE` · `STRING` |
| [CR Cycle LoRAs (Legacy)](ports-08.md#node-74) | `CR Cycle LoRAs` | 7 / 0 | `MODEL` · `CLIP` · `STRING` |
| [CR Cycle Models (Legacy)](ports-08.md#node-75) | `CR Cycle Models` | 7 / 0 | `MODEL` · `CLIP` · `VAE` … |
| [CR Cycle Text (Legacy)](ports-08.md#node-76) | `CR Cycle Text` | 5 / 0 | `STRING` |
| [CR Cycle Text Simple (Legacy)](ports-08.md#node-77) | `CR Cycle Text Simple` | 4 / 6 | `STRING` |
| [CR Image List (Legacy)](ports-08.md#node-78) | `CR Image List` | 0 / 11 | `IMAGE_LIST` · `STRING` |
| [CR Image List Simple (Legacy)](ports-08.md#node-79) | `CR Image List Simple` | 0 / 6 | `IMAGE_LIST_SIMPLE` · `STRING` |
| [CR LoRA List (Legacy)](ports-08.md#node-80) | `CR LoRA List` | 12 / 1 | `LORA_LIST` · `STRING` |
| [CR Model List (Legacy)](ports-09.md#node-81) | `CR Model List` | 10 / 1 | `MODEL_LIST` · `STRING` |
| [CR Prompt List Keyframes (Legacy)](ports-09.md#node-82) | `CR Prompt List Keyframes` | 2 / 0 | `STRING` |
| [CR Simple Prompt List (Legacy)](ports-09.md#node-83) | `CR Simple Prompt List` | 5 / 1 | `SIMPLE_PROMPT_LIST` · `STRING` |
| [CR Simple Prompt List Keyframes (Legacy)](ports-09.md#node-84) | `CR Simple Prompt List Keyframes` | 7 / 0 | `STRING` |
| [CR Text List Simple (Legacy)](ports-09.md#node-85) | `CR Text List Simple` | 0 / 6 | `TEXT_LIST_SIMPLE` · `STRING` |

<a name="group-19"></a>

### 🧩 Comfyroll Studio/🎥 Animation/📋 Schedule

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📋 CR Bit Schedule](ports-09.md#node-86) | `CR Bit Schedule` | 3 / 0 | `STRING` |
| [📋 CR Central Schedule](ports-09.md#node-87) | `CR Central Schedule` | 10 / 1 | `SCHEDULE` · `STRING` |
| [📋 CR Combine Schedules](ports-09.md#node-88) | `CR Combine Schedules` | 0 / 4 | `SCHEDULE` · `STRING` |
| [📋 CR Load Schedule From File](ports-09.md#node-89) | `CR Load Schedule From File` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Output Schedule To File](ports-09.md#node-90) | `CR Output Schedule To File` | 4 / 0 | Output node |
| [📋 CR Schedule Input Switch](ports-10.md#node-91) | `CR Schedule Input Switch` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Simple Schedule](ports-10.md#node-92) | `CR Simple Schedule` | 4 / 0 | `SCHEDULE` · `STRING` |

<a name="group-20"></a>

### 🧩 Comfyroll Studio/🎥 Animation/📑 Schedulers

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📑 CR Load Scheduled LoRAs](ports-10.md#node-93) | `CR Load Scheduled LoRAs` | 9 / 2 | `MODEL` · `CLIP` · `STRING` |
| [📑 CR Load Scheduled Models](ports-10.md#node-94) | `CR Load Scheduled Models` | 5 / 2 | `MODEL` · `CLIP` · `VAE` … |
| [📑 CR Prompt Scheduler](ports-10.md#node-95) | `CR Prompt Scheduler` | 5 / 5 | `STRING` · `FLOAT` |
| [📑 CR Simple Prompt Scheduler](ports-10.md#node-96) | `CR Simple Prompt Scheduler` | 3 / 0 | `STRING` · `FLOAT` |
| [📑 CR Simple Text Scheduler](ports-10.md#node-97) | `CR Simple Text Scheduler` | 2 / 0 | `STRING` |
| [📑 CR Simple Value Scheduler](ports-10.md#node-98) | `CR Simple Value Scheduler` | 2 / 0 | `INT` · `FLOAT` · `STRING` |
| [📑 CR Text Scheduler](ports-10.md#node-99) | `CR Text Scheduler` | 5 / 1 | `STRING` |
| [📑 CR Value Scheduler](ports-10.md#node-100) | `CR Value Scheduler` | 5 / 1 | `INT` · `FLOAT` · `STRING` |

<a name="group-21"></a>

### 🧩 Comfyroll Studio/🎥 Animation/📝 Prompt

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📝 CR Encode Scheduled Prompts](ports-11.md#node-101) | `CR Encode Scheduled Prompts` | 4 / 0 | `CONDITIONING` · `STRING` |
| [📝 CR Keyframe List](ports-11.md#node-102) | `CR Keyframe List` | 2 / 0 | `STRING` |

<a name="group-22"></a>

### 🧩 Comfyroll Studio/🎥 Animation/🔢 Interpolate

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔢 CR Gradient Float](ports-11.md#node-103) | `CR Gradient Float` | 6 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Gradient Integer](ports-11.md#node-104) | `CR Gradient Integer` | 6 / 0 | `INT` · `STRING` |
| [🔢 CR Increment Float](ports-11.md#node-105) | `CR Increment Float` | 5 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Increment Integer](ports-11.md#node-106) | `CR Increment Integer` | 5 / 0 | `INT` · `STRING` |
| [🔢 CR Interpolate Latents](ports-11.md#node-107) | `CR Interpolate Latents` | 4 / 0 | `LATENT` · `STRING` |

<a name="group-23"></a>

### 🧩 Comfyroll Studio/🎥 Animation/🛠️ Utils

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🛠️ CR Current Frame](ports-11.md#node-108) | `CR Current Frame` | 2 / 0 | `INT` |
| [🛠️ CR Debatch Frames](ports-11.md#node-109) | `CR Debatch Frames` | 1 / 0 | `IMAGE` |

<a name="group-24"></a>

### 🧩 Comfyroll Studio/👾 Graphics/🌁 Layout

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🌁 CR Color Panel](ports-11.md#node-110) | `CR Color Panel` | 3 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Diamond Panel](ports-12.md#node-111) | `CR Diamond Panel` | 2 / 0 | `IMAGE` · `STRING` |
| [🌁 CR Feathered Border](ports-12.md#node-112) | `CR Feathered Border` | 7 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Half Drop Panel](ports-12.md#node-113) | `CR Half Drop Panel` | 2 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Border](ports-12.md#node-114) | `CR Image Border` | 8 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Grid Panel](ports-12.md#node-115) | `CR Image Grid Panel` | 6 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Panel](ports-12.md#node-116) | `CR Image Panel` | 6 / 4 | `IMAGE` · `STRING` |
| [🌁 CR Overlay Transparent Image](ports-12.md#node-117) | `CR Overlay Transparent Image` | 7 / 0 | `IMAGE` |
| [🌁 CR Page Layout](ports-12.md#node-118) | `CR Page Layout` | 15 / 3 | `IMAGE` · `STRING` |
| [🌁 CR Simple Text Panel](ports-12.md#node-119) | `CR Simple Text Panel` | 11 / 2 | `IMAGE` · `STRING` |

<a name="group-25"></a>

### 🧩 Comfyroll Studio/👾 Graphics/🌈 Pattern

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🟥 CR Binary Pattern](ports-12.md#node-120) | `CR Binary Pattern` | 10 / 4 | `IMAGE` · `STRING` |
| [🟥 CR Simple Binary Pattern](ports-13.md#node-121) | `CR Simple Binary Pattern` | 3 / 0 | `IMAGE` · `STRING` |
| [🟦 CR Checker Pattern](ports-13.md#node-122) | `CR Checker Pattern` | 7 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Colors](ports-13.md#node-123) | `CR Starburst Colors` | 9 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Lines](ports-13.md#node-124) | `CR Starburst Lines` | 10 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Color Gradient](ports-13.md#node-125) | `CR Color Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Radial Gradient](ports-13.md#node-126) | `CR Radial Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟩 CR Polygons](ports-13.md#node-127) | `CR Polygons` | 9 / 3 | `IMAGE` · `STRING` |
| [🟪 CR Style Bars](ports-13.md#node-128) | `CR Style Bars` | 6 / 0 | `IMAGE` · `STRING` |
| [🟫 CR Color Bars](ports-13.md#node-129) | `CR Color Bars` | 8 / 2 | `IMAGE` · `STRING` |
| [🟫 CR Halftone Grid](ports-13.md#node-130) | `CR Halftone Grid` | 8 / 1 | `IMAGE` · `STRING` |

<a name="group-26"></a>

### 🧩 Comfyroll Studio/👾 Graphics/🎨 Filter

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎨 CR Color Tint](ports-14.md#node-131) | `CR Color Tint` | 3 / 1 | `IMAGE` · `STRING` |
| [🎨 CR Vignette Filter](ports-14.md#node-132) | `CR Vignette Filter` | 7 / 0 | `IMAGE` · `MASK` · `STRING` |
| [🎨 Halftone Filter](ports-14.md#node-133) | `CR Halftone Filter` | 12 / 0 | `IMAGE` · `STRING` |

<a name="group-27"></a>

### 🧩 Comfyroll Studio/👾 Graphics/📱 Template

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [📱 CR Comic Panel Templates](ports-14.md#node-134) | `CR Comic Panel Templates` | 9 / 5 | `IMAGE` · `STRING` |
| [📱 CR Seamless Checker](ports-14.md#node-135) | `CR Seamless Checker` | 3 / 0 | `STRING` |
| [📱 CR Simple Banner](ports-14.md#node-136) | `CR Simple Banner` | 8 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Image Compare](ports-14.md#node-137) | `CR Simple Image Compare` | 7 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Meme Template](ports-14.md#node-138) | `CR Simple Meme Template` | 10 / 2 | `IMAGE` · `STRING` |
| [📱 CR Thumbnail Preview](ports-14.md#node-139) | `CR Thumbnail Preview` | 3 / 0 | `STRING` |

<a name="group-28"></a>

### 🧩 Comfyroll Studio/👾 Graphics/🔤 Text

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔤 CR Overlay Text](ports-14.md#node-140) | `CR Overlay Text` | 13 / 1 | `IMAGE` · `STRING` |
| [🔤️ CR Composite Text](ports-15.md#node-141) | `CR Composite Text` | 13 / 0 | `IMAGE` · `STRING` |
| [🔤️ CR Draw Text](ports-15.md#node-142) | `CR Draw Text` | 15 / 2 | `IMAGE` · `STRING` |
| [🔤️ CR Mask Text](ports-15.md#node-143) | `CR Mask Text` | 13 / 1 | `IMAGE` · `STRING` |
| [🔤️ CR Select Font](ports-15.md#node-144) | `CR Select Font` | 1 / 0 | `*` · `STRING` |
| [🔤️ CR Simple Text Watermark](ports-15.md#node-145) | `CR Simple Text Watermark` | 9 / 1 | `IMAGE` · `STRING` |

<a name="group-29"></a>

### 🧩 Comfyroll Studio/👾 Graphics/🟣 Shape

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔵 CR Random Shape Pattern](ports-15.md#node-146) | `CR Random Shape Pattern` | 6 / 2 | `IMAGE` · `STRING` |
| [🟡 CR Draw Shape](ports-15.md#node-147) | `CR Draw Shape` | 9 / 2 | `IMAGE` · `STRING` |
| [🟢 CR Draw Pie](ports-15.md#node-148) | `CR Draw Pie` | 10 / 2 | `IMAGE` · `STRING` |

<a name="group-30"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/⚙️ Other

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⚙️ CR Clamp Value](ports-15.md#node-149) | `CR Clamp Value` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Get Parameter From Prompt](ports-15.md#node-150) | `CR Get Parameter From Prompt` | 2 / 0 | `STRING` · `*` · `FLOAT` … |
| [⚙️ CR Integer Multiple](ports-16.md#node-151) | `CR Integer Multiple` | 2 / 0 | `INT` · `STRING` |
| [⚙️ CR Math Operation](ports-16.md#node-152) | `CR Math Operation` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Select ISO Size](ports-16.md#node-153) | `CR Select ISO Size` | 1 / 0 | `INT` · `STRING` |
| [⚙️ CR Select Resize Method](ports-16.md#node-154) | `CR Select Resize Method` | 1 / 0 | `*` · `STRING` |
| [⚙️ CR Value](ports-16.md#node-155) | `CR Value` | 1 / 0 | `FLOAT` · `INT` · `STRING` |

<a name="group-31"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🎲 Random

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎲 CR Random Hex Color](ports-16.md#node-156) | `CR Random Hex Color` | 1 / 0 | `STRING` |
| [🎲 CR Random Multiline Colors](ports-16.md#node-157) | `CR Random Multiline Colors` | 3 / 0 | `STRING` |
| [🎲 CR Random Multiline Values](ports-16.md#node-158) | `CR Random Multiline Values` | 6 / 0 | `*` · `STRING` |
| [🎲 CR Random Panel Codes](ports-16.md#node-159) | `CR Random Panel Codes` | 4 / 0 | `STRING` |
| [🎲 CR Random RGB](ports-16.md#node-160) | `CR Random RGB` | 1 / 0 | `STRING` |
| [🎲 CR Random RGB Gradient](ports-17.md#node-161) | `CR Random RGB Gradient` | 2 / 0 | `STRING` |

<a name="group-32"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔀 Conditional

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⚙️ CR Set Switch From String](ports-17.md#node-162) | `CR Set Switch From String` | 1 / 4 | `INT` · `STRING` |
| [⚙️ CR Set Value On Binary](ports-17.md#node-163) | `CR Set Value On Binary` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value On Boolean](ports-17.md#node-164) | `CR Set Value On Boolean` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value on String](ports-17.md#node-165) | `CR Set Value on String` | 1 / 3 | `*` · `BOOLEAN` · `STRING` |

<a name="group-33"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔀 Logic

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔀 CR Clip Input Switch](ports-17.md#node-166) | `CR Clip Input Switch` | 1 / 2 | `CLIP` · `STRING` |
| [🔀 CR Conditioning Input Switch](ports-17.md#node-167) | `CR Conditioning Input Switch` | 1 / 2 | `CONDITIONING` · `STRING` |
| [🔀 CR ControlNet Input Switch](ports-17.md#node-168) | `CR ControlNet Input Switch` | 3 / 2 | `CONTROL_NET` · `STRING` |
| [🔀 CR Image Input Switch](ports-17.md#node-169) | `CR Image Input Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔀 CR Image Input Switch (4 way)](ports-17.md#node-170) | `CR Image Input Switch (4 way)` | 1 / 4 | `IMAGE` · `STRING` |
| [🔀 CR Latent Input Switch](ports-18.md#node-171) | `CR Latent Input Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔀 CR Model Input Switch](ports-18.md#node-172) | `CR Model Input Switch` | 1 / 2 | `MODEL` · `STRING` |
| [🔀 CR Switch Model and CLIP](ports-18.md#node-173) | `CR Switch Model and CLIP` | 5 / 0 | `MODEL` · `CLIP` · `STRING` |
| [🔀 CR Text Input Switch](ports-18.md#node-174) | `CR Text Input Switch` | 1 / 2 | `STRING` |
| [🔀 CR Text Input Switch (4 way)](ports-18.md#node-175) | `CR Text Input Switch (4 way)` | 1 / 4 | `STRING` |
| [🔀 CR VAE Input Switch](ports-18.md#node-176) | `CR VAE Input Switch` | 1 / 2 | `VAE` · `STRING` |

<a name="group-34"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔂 Process

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔂 CR Batch Process Switch](ports-18.md#node-177) | `CR Batch Process Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔂 CR Hires Fix Process Switch](ports-18.md#node-178) | `CR Hires Fix Process Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔂 CR Img2Img Process Switch](ports-18.md#node-179) | `CR Img2Img Process Switch` | 1 / 2 | `LATENT` · `STRING` |

<a name="group-35"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔢 Index

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔢 CR Index](ports-18.md#node-180) | `CR Index` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Increment](ports-19.md#node-181) | `CR Index Increment` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Multiply](ports-19.md#node-182) | `CR Index Multiply` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Reset](ports-19.md#node-183) | `CR Index Reset` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Trigger](ports-19.md#node-184) | `CR Trigger` | 2 / 0 | `INT` · `BOOLEAN` · `STRING` |

<a name="group-36"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔤 Text

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔤 CR Multiline Text](ports-19.md#node-185) | `CR Multiline Text` | 6 / 0 | `*` · `STRING` |
| [🔤 CR Save Text To File](ports-19.md#node-186) | `CR Save Text To File` | 4 / 0 | `STRING` |
| [🔤 CR Split String](ports-19.md#node-187) | `CR Split String` | 1 / 1 | `*` · `STRING` |
| [🔤 CR Text](ports-19.md#node-188) | `CR Text` | 1 / 0 | `*` · `STRING` |
| [🔤 CR Text Concatenate](ports-19.md#node-189) | `CR Text Concatenate` | 0 / 3 | `*` · `STRING` |
| [🔤 CR Text Length](ports-19.md#node-190) | `CR Text Length` | 1 / 0 | `INT` · `STRING` |
| [🔤 CR Text Operation](ports-20.md#node-191) | `CR Text Operation` | 2 / 0 | `*` · `STRING` |
| [🔤 CR Text Replace](ports-20.md#node-192) | `CR Text Replace` | 1 / 6 | `*` · `STRING` |
| [🔤 Text Blacklist](ports-20.md#node-193) | `CR Text Blacklist` | 2 / 1 | `*` · `STRING` |

<a name="group-37"></a>

### 🧩 Comfyroll Studio/🛠️ Utils/🔧 Conversion

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔧 CR Float To Integer](ports-20.md#node-194) | `CR Float To Integer` | 1 / 0 | `INT` · `STRING` |
| [🔧 CR Float To String](ports-20.md#node-195) | `CR Float To String` | 1 / 0 | `STRING` |
| [🔧 CR Integer To String](ports-20.md#node-196) | `CR Integer To String` | 1 / 0 | `STRING` |
| [🔧 CR String To Boolean](ports-20.md#node-197) | `CR String To Boolean` | 1 / 0 | `BOOLEAN` · `STRING` |
| [🔧 CR String To Combo](ports-20.md#node-198) | `CR String To Combo` | 1 / 0 | `*` · `STRING` |
| [🔧 CR String To Number](ports-20.md#node-199) | `CR String To Number` | 2 / 0 | `INT` · `FLOAT` · `STRING` |
