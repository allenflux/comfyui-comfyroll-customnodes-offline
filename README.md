<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Comfyroll Custom Nodes · 按画幅预设批量设置图像尺寸"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/163-cr-color-panel.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为批量出图和动画制作提供画幅预设、模型与 LoRA 组合、分支开关及参数调度工具。可以先统一宽高比，再让多个分支共用同一组生成设置。

## 使用示例

![选择画幅预设 → 设定横竖方向 → 指定批量大小 → 输出空潜变量](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**199** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-comfyroll-customnodes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **⛏️ CR Apply Model Merge**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [⛏️ CR Apply Model Merge](docs-cn/ports-01.md#node-1) | `CR Apply Model Merge` | 4 / 0 | `MODEL` · `CLIP` · `STRING` |
| [⛏️ CR Model Merge Stack](docs-cn/ports-01.md#node-2) | `CR Model Merge Stack` | 12 / 1 | `MODEL_STACK` · `STRING` |
| [🌟 CR SDXL Base Prompt Encoder](docs-cn/ports-01.md#node-3) | `CR SDXL Base Prompt Encoder` | 12 / 0 | `CONDITIONING` · `STRING` |
| [🌟 CR SDXL Prompt Mix Presets](docs-cn/ports-01.md#node-4) | `CR SDXL Prompt Mix Presets` | 0 / 5 | `STRING` |
| [🌟 CR SDXL Style Text](docs-cn/ports-01.md#node-5) | `CR SDXL Style Text` | 2 / 0 | `STRING` |
| [🔀️ CR Pipe Switch](docs-cn/ports-01.md#node-6) | `CR Pipe Switch` | 3 / 0 | `PIPE_LINE` · `STRING` |
| [✈️ CR Module Input](docs-cn/ports-01.md#node-7) | `CR Module Input` | 1 / 0 | `PIPE_LINE` · `MODEL` · `CONDITIONING` … |
| [✈️ CR Module Output](docs-cn/ports-01.md#node-8) | `CR Module Output` | 1 / 9 | `PIPE_LINE` · `STRING` |
| [✈️ CR Module Pipe Loader](docs-cn/ports-01.md#node-9) | `CR Module Pipe Loader` | 0 / 9 | `PIPE_LINE` · `STRING` |
| [🚌 CR 8 Channel In](docs-cn/ports-01.md#node-10) | `CR 8 Channel In` | 0 / 9 | `PIPE_LINE` · `STRING` |
| [🚌 CR 8 Channel Out](docs-cn/ports-02.md#node-11) | `CR 8 Channel Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🚌 CR Data Bus In](docs-cn/ports-02.md#node-12) | `CR Data Bus In` | 0 / 5 | `PIPE_LINE` · `STRING` |
| [🚌 CR Data Bus Out](docs-cn/ports-02.md#node-13) | `CR Data Bus Out` | 1 / 0 | `PIPE_LINE` · `*` · `STRING` |
| [🛩 CR Image Pipe In](docs-cn/ports-02.md#node-14) | `CR Image Pipe In` | 0 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Edit](docs-cn/ports-02.md#node-15) | `CR Image Pipe Edit` | 1 / 4 | `PIPE_LINE` · `STRING` |
| [🛩️ CR Image Pipe Out](docs-cn/ports-02.md#node-16) | `CR Image Pipe Out` | 1 / 0 | `PIPE_LINE` · `IMAGE` · `INT` … |
| [CR Aspect Ratio SDXL (Legacy)](docs-cn/ports-02.md#node-17) | `CR Aspect Ratio SDXL` | 7 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR Image Size (Legacy)](docs-cn/ports-02.md#node-18) | `CR Image Size` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [CR SDXL Prompt Mixer (Legacy)](docs-cn/ports-02.md#node-19) | `CR SDXL Prompt Mixer` | 0 / 5 | `STRING` |
| [CR Seed to Int (Legacy)](docs-cn/ports-02.md#node-20) | `CR Seed to Int` | 1 / 0 | `INT` · `STRING` |
| [💊 CR Apply LoRA Stack](docs-cn/ports-03.md#node-21) | `CR Apply LoRA Stack` | 3 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR Load LoRA](docs-cn/ports-03.md#node-22) | `CR Load LoRA` | 6 / 0 | `MODEL` · `CLIP` · `STRING` |
| [💊 CR LoRA Stack](docs-cn/ports-03.md#node-23) | `CR LoRA Stack` | 12 / 1 | `LORA_STACK` · `STRING` |
| [💊 CR Random LoRA Stack](docs-cn/ports-03.md#node-24) | `CR Random LoRA Stack` | 18 / 1 | `LORA_STACK` |
| [💊 CR Random Weight LoRA](docs-cn/ports-03.md#node-25) | `CR Random Weight LoRA` | 7 / 1 | `LORA_STACK` |
| [📉 CR XY From Folder](docs-cn/ports-03.md#node-26) | `CR XY From Folder` | 8 / 1 | `IMAGE` · `BOOLEAN` · `STRING` |
| [📉 CR XY Index](docs-cn/ports-03.md#node-27) | `CR XY Index` | 3 / 0 | `INT` · `STRING` |
| [📉 CR XY Interpolate](docs-cn/ports-03.md#node-28) | `CR XY Interpolate` | 10 / 0 | `FLOAT` · `STRING` · `BOOLEAN` |
| [📉 CR XY List](docs-cn/ports-03.md#node-29) | `CR XY List` | 9 / 0 | `STRING` · `BOOLEAN` |
| [📉 CR XY Save Grid Image](docs-cn/ports-03.md#node-30) | `CR XY Save Grid Image` | 5 / 2 | 执行终点 |
| [📜 CR Binary To Bit List](docs-cn/ports-04.md#node-31) | `CR Binary To Bit List` | 1 / 0 | `STRING` |
| [📜 CR Float Range List](docs-cn/ports-04.md#node-32) | `CR Float Range List` | 9 / 0 | `FLOAT` · `STRING` |
| [📜 CR Integer Range List](docs-cn/ports-04.md#node-33) | `CR Integer Range List` | 5 / 0 | `INT` · `STRING` |
| [📜 CR Load Text List](docs-cn/ports-04.md#node-34) | `CR Load Text List` | 3 / 0 | `STRING` |
| [📜 CR Prompt List](docs-cn/ports-04.md#node-35) | `CR Prompt List` | 5 / 0 | `STRING` |
| [📜 CR Simple List](docs-cn/ports-04.md#node-36) | `CR Simple List` | 1 / 0 | `*` · `STRING` |
| [📜 CR Text Cycler](docs-cn/ports-04.md#node-37) | `CR Text Cycler` | 3 / 0 | `*` · `STRING` |
| [📜 CR Text List](docs-cn/ports-04.md#node-38) | `CR Text List` | 3 / 0 | `STRING` |
| [📜 CR Value Cycler](docs-cn/ports-04.md#node-39) | `CR Value Cycler` | 3 / 0 | `FLOAT` · `INT` · `STRING` |
| [⌨️ CR Font File List](docs-cn/ports-04.md#node-40) | `CR Font File List` | 3 / 1 | `*` · `STRING` |
| [⌨️ CR Load GIF As List](docs-cn/ports-05.md#node-41) | `CR Load GIF As List` | 4 / 1 | `IMAGE` · `MASK` · `STRING` |
| [⌨️ CR Load Image List](docs-cn/ports-05.md#node-42) | `CR Load Image List` | 3 / 1 | `IMAGE` · `STRING` |
| [⌨️ CR Load Image List Plus](docs-cn/ports-05.md#node-43) | `CR Load Image List Plus` | 3 / 1 | `IMAGE` · `MASK` · `INT` … |
| [🛠️ CR Batch Images From List](docs-cn/ports-05.md#node-44) | `CR Batch Images From List` | 1 / 0 | `IMAGE` · `STRING` |
| [🛠️ CR Intertwine Lists](docs-cn/ports-05.md#node-45) | `CR Intertwine Lists` | 2 / 0 | `STRING` |
| [🛠️ CR Repeater](docs-cn/ports-05.md#node-46) | `CR Repeater` | 2 / 0 | `*` · `STRING` |
| [🛠️ CR Text List To String](docs-cn/ports-05.md#node-47) | `CR Text List To String` | 1 / 0 | `STRING` |
| [🛠️ CR XY Product](docs-cn/ports-05.md#node-48) | `CR XY Product` | 2 / 0 | `*` · `STRING` |
| [⚙️ CR Combine Prompt](docs-cn/ports-05.md#node-49) | `CR Combine Prompt` | 0 / 5 | `STRING` |
| [⚙️ CR Conditioning Mixer](docs-cn/ports-05.md#node-50) | `CR Conditioning Mixer` | 4 / 0 | `CONDITIONING` · `STRING` |
| [⚙️ CR Latent Batch Size](docs-cn/ports-06.md#node-51) | `CR Latent Batch Size` | 2 / 0 | `LATENT` |
| [⚙️ CR Prompt Text](docs-cn/ports-06.md#node-52) | `CR Prompt Text` | 1 / 0 | `STRING` |
| [⚙️ CR VAE Decode](docs-cn/ports-06.md#node-53) | `CR VAE Decode` | 4 / 0 | `IMAGE` · `STRING` |
| [🌱 CR Seed](docs-cn/ports-06.md#node-54) | `CR Seed` | 1 / 0 | `INT` · `STRING` |
| [💾 CR Image Output](docs-cn/ports-06.md#node-55) | `CR Image Output` | 5 / 1 | `BOOLEAN` |
| [🔮 CR Select Model](docs-cn/ports-06.md#node-56) | `CR Select Model` | 6 / 0 | `MODEL` · `CLIP` · `VAE` … |
| [🔍 CR Apply Multi Upscale](docs-cn/ports-06.md#node-57) | `CR Apply Multi Upscale` | 5 / 0 | `IMAGE` · `STRING` |
| [🔍 CR Multi Upscale Stack](docs-cn/ports-06.md#node-58) | `CR Multi Upscale Stack` | 9 / 1 | `UPSCALE_STACK` · `STRING` |
| [🔍 CR Upscale Image](docs-cn/ports-06.md#node-59) | `CR Upscale Image` | 8 / 0 | `IMAGE` · `STRING` |
| [🔳 CR Aspect Ratio](docs-cn/ports-06.md#node-60) | `CR Aspect Ratio` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR Aspect Ratio Banners](docs-cn/ports-07.md#node-61) | `CR Aspect Ratio Banners` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR Aspect Ratio Social Media](docs-cn/ports-07.md#node-62) | `CR Aspect Ratio Social Media` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SD1.5 Aspect Ratio](docs-cn/ports-07.md#node-63) | `CR SD1.5 Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR SDXL Aspect Ratio](docs-cn/ports-07.md#node-64) | `CR SDXL Aspect Ratio` | 6 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🔳 CR\_Aspect Ratio For Print](docs-cn/ports-07.md#node-65) | `CR_Aspect Ratio For Print` | 7 / 0 | `INT` · `FLOAT` · `LATENT` … |
| [🕹️ CR Apply ControlNet](docs-cn/ports-07.md#node-66) | `CR Apply ControlNet` | 5 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Apply Multi-ControlNet](docs-cn/ports-07.md#node-67) | `CR Apply Multi-ControlNet` | 4 / 0 | `CONDITIONING` · `STRING` |
| [🕹️ CR Multi-ControlNet Stack](docs-cn/ports-07.md#node-68) | `CR Multi-ControlNet Stack` | 0 / 19 | `CONTROL_NET_STACK` · `STRING` |
| [⌨️ CR Load Animation Frames](docs-cn/ports-07.md#node-69) | `CR Load Animation Frames` | 3 / 0 | `IMAGE` · `STRING` |
| [⌨️ CR Load Flow Frames](docs-cn/ports-07.md#node-70) | `CR Load Flow Frames` | 4 / 2 | `IMAGE` · `INT` · `STRING` |
| [⌨️ CR Output Flow Frames](docs-cn/ports-08.md#node-71) | `CR Output Flow Frames` | 4 / 2 | 执行终点 |
| [CR Cycle Images (Legacy)](docs-cn/ports-08.md#node-72) | `CR Cycle Images` | 5 / 0 | `IMAGE` · `STRING` |
| [CR Cycle Images Simple (Legacy)](docs-cn/ports-08.md#node-73) | `CR Cycle Images Simple` | 4 / 6 | `IMAGE` · `STRING` |
| [CR Cycle LoRAs (Legacy)](docs-cn/ports-08.md#node-74) | `CR Cycle LoRAs` | 7 / 0 | `MODEL` · `CLIP` · `STRING` |
| [CR Cycle Models (Legacy)](docs-cn/ports-08.md#node-75) | `CR Cycle Models` | 7 / 0 | `MODEL` · `CLIP` · `VAE` … |
| [CR Cycle Text (Legacy)](docs-cn/ports-08.md#node-76) | `CR Cycle Text` | 5 / 0 | `STRING` |
| [CR Cycle Text Simple (Legacy)](docs-cn/ports-08.md#node-77) | `CR Cycle Text Simple` | 4 / 6 | `STRING` |
| [CR Image List (Legacy)](docs-cn/ports-08.md#node-78) | `CR Image List` | 0 / 11 | `IMAGE_LIST` · `STRING` |
| [CR Image List Simple (Legacy)](docs-cn/ports-08.md#node-79) | `CR Image List Simple` | 0 / 6 | `IMAGE_LIST_SIMPLE` · `STRING` |
| [CR LoRA List (Legacy)](docs-cn/ports-08.md#node-80) | `CR LoRA List` | 12 / 1 | `LORA_LIST` · `STRING` |
| [CR Model List (Legacy)](docs-cn/ports-09.md#node-81) | `CR Model List` | 10 / 1 | `MODEL_LIST` · `STRING` |
| [CR Prompt List Keyframes (Legacy)](docs-cn/ports-09.md#node-82) | `CR Prompt List Keyframes` | 2 / 0 | `STRING` |
| [CR Simple Prompt List (Legacy)](docs-cn/ports-09.md#node-83) | `CR Simple Prompt List` | 5 / 1 | `SIMPLE_PROMPT_LIST` · `STRING` |
| [CR Simple Prompt List Keyframes (Legacy)](docs-cn/ports-09.md#node-84) | `CR Simple Prompt List Keyframes` | 7 / 0 | `STRING` |
| [CR Text List Simple (Legacy)](docs-cn/ports-09.md#node-85) | `CR Text List Simple` | 0 / 6 | `TEXT_LIST_SIMPLE` · `STRING` |
| [📋 CR Bit Schedule](docs-cn/ports-09.md#node-86) | `CR Bit Schedule` | 3 / 0 | `STRING` |
| [📋 CR Central Schedule](docs-cn/ports-09.md#node-87) | `CR Central Schedule` | 10 / 1 | `SCHEDULE` · `STRING` |
| [📋 CR Combine Schedules](docs-cn/ports-09.md#node-88) | `CR Combine Schedules` | 0 / 4 | `SCHEDULE` · `STRING` |
| [📋 CR Load Schedule From File](docs-cn/ports-09.md#node-89) | `CR Load Schedule From File` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Output Schedule To File](docs-cn/ports-09.md#node-90) | `CR Output Schedule To File` | 4 / 0 | 执行终点 |
| [📋 CR Schedule Input Switch](docs-cn/ports-10.md#node-91) | `CR Schedule Input Switch` | 3 / 0 | `SCHEDULE` · `STRING` |
| [📋 CR Simple Schedule](docs-cn/ports-10.md#node-92) | `CR Simple Schedule` | 4 / 0 | `SCHEDULE` · `STRING` |
| [📑 CR Load Scheduled LoRAs](docs-cn/ports-10.md#node-93) | `CR Load Scheduled LoRAs` | 9 / 2 | `MODEL` · `CLIP` · `STRING` |
| [📑 CR Load Scheduled Models](docs-cn/ports-10.md#node-94) | `CR Load Scheduled Models` | 5 / 2 | `MODEL` · `CLIP` · `VAE` … |
| [📑 CR Prompt Scheduler](docs-cn/ports-10.md#node-95) | `CR Prompt Scheduler` | 5 / 5 | `STRING` · `FLOAT` |
| [📑 CR Simple Prompt Scheduler](docs-cn/ports-10.md#node-96) | `CR Simple Prompt Scheduler` | 3 / 0 | `STRING` · `FLOAT` |
| [📑 CR Simple Text Scheduler](docs-cn/ports-10.md#node-97) | `CR Simple Text Scheduler` | 2 / 0 | `STRING` |
| [📑 CR Simple Value Scheduler](docs-cn/ports-10.md#node-98) | `CR Simple Value Scheduler` | 2 / 0 | `INT` · `FLOAT` · `STRING` |
| [📑 CR Text Scheduler](docs-cn/ports-10.md#node-99) | `CR Text Scheduler` | 5 / 1 | `STRING` |
| [📑 CR Value Scheduler](docs-cn/ports-10.md#node-100) | `CR Value Scheduler` | 5 / 1 | `INT` · `FLOAT` · `STRING` |
| [📝 CR Encode Scheduled Prompts](docs-cn/ports-11.md#node-101) | `CR Encode Scheduled Prompts` | 4 / 0 | `CONDITIONING` · `STRING` |
| [📝 CR Keyframe List](docs-cn/ports-11.md#node-102) | `CR Keyframe List` | 2 / 0 | `STRING` |
| [🔢 CR Gradient Float](docs-cn/ports-11.md#node-103) | `CR Gradient Float` | 6 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Gradient Integer](docs-cn/ports-11.md#node-104) | `CR Gradient Integer` | 6 / 0 | `INT` · `STRING` |
| [🔢 CR Increment Float](docs-cn/ports-11.md#node-105) | `CR Increment Float` | 5 / 0 | `FLOAT` · `STRING` |
| [🔢 CR Increment Integer](docs-cn/ports-11.md#node-106) | `CR Increment Integer` | 5 / 0 | `INT` · `STRING` |
| [🔢 CR Interpolate Latents](docs-cn/ports-11.md#node-107) | `CR Interpolate Latents` | 4 / 0 | `LATENT` · `STRING` |
| [🛠️ CR Current Frame](docs-cn/ports-11.md#node-108) | `CR Current Frame` | 2 / 0 | `INT` |
| [🛠️ CR Debatch Frames](docs-cn/ports-11.md#node-109) | `CR Debatch Frames` | 1 / 0 | `IMAGE` |
| [🌁 CR Color Panel](docs-cn/ports-11.md#node-110) | `CR Color Panel` | 3 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Diamond Panel](docs-cn/ports-12.md#node-111) | `CR Diamond Panel` | 2 / 0 | `IMAGE` · `STRING` |
| [🌁 CR Feathered Border](docs-cn/ports-12.md#node-112) | `CR Feathered Border` | 7 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Half Drop Panel](docs-cn/ports-12.md#node-113) | `CR Half Drop Panel` | 2 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Border](docs-cn/ports-12.md#node-114) | `CR Image Border` | 8 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Grid Panel](docs-cn/ports-12.md#node-115) | `CR Image Grid Panel` | 6 / 1 | `IMAGE` · `STRING` |
| [🌁 CR Image Panel](docs-cn/ports-12.md#node-116) | `CR Image Panel` | 6 / 4 | `IMAGE` · `STRING` |
| [🌁 CR Overlay Transparent Image](docs-cn/ports-12.md#node-117) | `CR Overlay Transparent Image` | 7 / 0 | `IMAGE` |
| [🌁 CR Page Layout](docs-cn/ports-12.md#node-118) | `CR Page Layout` | 15 / 3 | `IMAGE` · `STRING` |
| [🌁 CR Simple Text Panel](docs-cn/ports-12.md#node-119) | `CR Simple Text Panel` | 11 / 2 | `IMAGE` · `STRING` |
| [🟥 CR Binary Pattern](docs-cn/ports-12.md#node-120) | `CR Binary Pattern` | 10 / 4 | `IMAGE` · `STRING` |
| [🟥 CR Simple Binary Pattern](docs-cn/ports-13.md#node-121) | `CR Simple Binary Pattern` | 3 / 0 | `IMAGE` · `STRING` |
| [🟦 CR Checker Pattern](docs-cn/ports-13.md#node-122) | `CR Checker Pattern` | 7 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Colors](docs-cn/ports-13.md#node-123) | `CR Starburst Colors` | 9 / 2 | `IMAGE` · `STRING` |
| [🟧 CR Starburst Lines](docs-cn/ports-13.md#node-124) | `CR Starburst Lines` | 10 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Color Gradient](docs-cn/ports-13.md#node-125) | `CR Color Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟨 CR Radial Gradient](docs-cn/ports-13.md#node-126) | `CR Radial Gradient` | 7 / 2 | `IMAGE` · `STRING` |
| [🟩 CR Polygons](docs-cn/ports-13.md#node-127) | `CR Polygons` | 9 / 3 | `IMAGE` · `STRING` |
| [🟪 CR Style Bars](docs-cn/ports-13.md#node-128) | `CR Style Bars` | 6 / 0 | `IMAGE` · `STRING` |
| [🟫 CR Color Bars](docs-cn/ports-13.md#node-129) | `CR Color Bars` | 8 / 2 | `IMAGE` · `STRING` |
| [🟫 CR Halftone Grid](docs-cn/ports-13.md#node-130) | `CR Halftone Grid` | 8 / 1 | `IMAGE` · `STRING` |
| [🎨 CR Color Tint](docs-cn/ports-14.md#node-131) | `CR Color Tint` | 3 / 1 | `IMAGE` · `STRING` |
| [🎨 CR Vignette Filter](docs-cn/ports-14.md#node-132) | `CR Vignette Filter` | 7 / 0 | `IMAGE` · `MASK` · `STRING` |
| [🎨 Halftone Filter](docs-cn/ports-14.md#node-133) | `CR Halftone Filter` | 12 / 0 | `IMAGE` · `STRING` |
| [📱 CR Comic Panel Templates](docs-cn/ports-14.md#node-134) | `CR Comic Panel Templates` | 9 / 5 | `IMAGE` · `STRING` |
| [📱 CR Seamless Checker](docs-cn/ports-14.md#node-135) | `CR Seamless Checker` | 3 / 0 | `STRING` |
| [📱 CR Simple Banner](docs-cn/ports-14.md#node-136) | `CR Simple Banner` | 8 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Image Compare](docs-cn/ports-14.md#node-137) | `CR Simple Image Compare` | 7 / 2 | `IMAGE` · `STRING` |
| [📱 CR Simple Meme Template](docs-cn/ports-14.md#node-138) | `CR Simple Meme Template` | 10 / 2 | `IMAGE` · `STRING` |
| [📱 CR Thumbnail Preview](docs-cn/ports-14.md#node-139) | `CR Thumbnail Preview` | 3 / 0 | `STRING` |
| [🔤 CR Overlay Text](docs-cn/ports-14.md#node-140) | `CR Overlay Text` | 13 / 1 | `IMAGE` · `STRING` |
| [🔤️ CR Composite Text](docs-cn/ports-15.md#node-141) | `CR Composite Text` | 13 / 0 | `IMAGE` · `STRING` |
| [🔤️ CR Draw Text](docs-cn/ports-15.md#node-142) | `CR Draw Text` | 15 / 2 | `IMAGE` · `STRING` |
| [🔤️ CR Mask Text](docs-cn/ports-15.md#node-143) | `CR Mask Text` | 13 / 1 | `IMAGE` · `STRING` |
| [🔤️ CR Select Font](docs-cn/ports-15.md#node-144) | `CR Select Font` | 1 / 0 | `*` · `STRING` |
| [🔤️ CR Simple Text Watermark](docs-cn/ports-15.md#node-145) | `CR Simple Text Watermark` | 9 / 1 | `IMAGE` · `STRING` |
| [🔵 CR Random Shape Pattern](docs-cn/ports-15.md#node-146) | `CR Random Shape Pattern` | 6 / 2 | `IMAGE` · `STRING` |
| [🟡 CR Draw Shape](docs-cn/ports-15.md#node-147) | `CR Draw Shape` | 9 / 2 | `IMAGE` · `STRING` |
| [🟢 CR Draw Pie](docs-cn/ports-15.md#node-148) | `CR Draw Pie` | 10 / 2 | `IMAGE` · `STRING` |
| [⚙️ CR Clamp Value](docs-cn/ports-15.md#node-149) | `CR Clamp Value` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Get Parameter From Prompt](docs-cn/ports-15.md#node-150) | `CR Get Parameter From Prompt` | 2 / 0 | `STRING` · `*` · `FLOAT` … |
| [⚙️ CR Integer Multiple](docs-cn/ports-16.md#node-151) | `CR Integer Multiple` | 2 / 0 | `INT` · `STRING` |
| [⚙️ CR Math Operation](docs-cn/ports-16.md#node-152) | `CR Math Operation` | 3 / 0 | `FLOAT` · `STRING` |
| [⚙️ CR Select ISO Size](docs-cn/ports-16.md#node-153) | `CR Select ISO Size` | 1 / 0 | `INT` · `STRING` |
| [⚙️ CR Select Resize Method](docs-cn/ports-16.md#node-154) | `CR Select Resize Method` | 1 / 0 | `*` · `STRING` |
| [⚙️ CR Value](docs-cn/ports-16.md#node-155) | `CR Value` | 1 / 0 | `FLOAT` · `INT` · `STRING` |
| [🎲 CR Random Hex Color](docs-cn/ports-16.md#node-156) | `CR Random Hex Color` | 1 / 0 | `STRING` |
| [🎲 CR Random Multiline Colors](docs-cn/ports-16.md#node-157) | `CR Random Multiline Colors` | 3 / 0 | `STRING` |
| [🎲 CR Random Multiline Values](docs-cn/ports-16.md#node-158) | `CR Random Multiline Values` | 6 / 0 | `*` · `STRING` |
| [🎲 CR Random Panel Codes](docs-cn/ports-16.md#node-159) | `CR Random Panel Codes` | 4 / 0 | `STRING` |
| [🎲 CR Random RGB](docs-cn/ports-16.md#node-160) | `CR Random RGB` | 1 / 0 | `STRING` |
| [🎲 CR Random RGB Gradient](docs-cn/ports-17.md#node-161) | `CR Random RGB Gradient` | 2 / 0 | `STRING` |
| [⚙️ CR Set Switch From String](docs-cn/ports-17.md#node-162) | `CR Set Switch From String` | 1 / 4 | `INT` · `STRING` |
| [⚙️ CR Set Value On Binary](docs-cn/ports-17.md#node-163) | `CR Set Value On Binary` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value On Boolean](docs-cn/ports-17.md#node-164) | `CR Set Value On Boolean` | 3 / 0 | `INT` · `FLOAT` · `STRING` |
| [⚙️ CR Set Value on String](docs-cn/ports-17.md#node-165) | `CR Set Value on String` | 1 / 3 | `*` · `BOOLEAN` · `STRING` |
| [🔀 CR Clip Input Switch](docs-cn/ports-17.md#node-166) | `CR Clip Input Switch` | 1 / 2 | `CLIP` · `STRING` |
| [🔀 CR Conditioning Input Switch](docs-cn/ports-17.md#node-167) | `CR Conditioning Input Switch` | 1 / 2 | `CONDITIONING` · `STRING` |
| [🔀 CR ControlNet Input Switch](docs-cn/ports-17.md#node-168) | `CR ControlNet Input Switch` | 3 / 2 | `CONTROL_NET` · `STRING` |
| [🔀 CR Image Input Switch](docs-cn/ports-17.md#node-169) | `CR Image Input Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔀 CR Image Input Switch (4 way)](docs-cn/ports-17.md#node-170) | `CR Image Input Switch (4 way)` | 1 / 4 | `IMAGE` · `STRING` |
| [🔀 CR Latent Input Switch](docs-cn/ports-18.md#node-171) | `CR Latent Input Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔀 CR Model Input Switch](docs-cn/ports-18.md#node-172) | `CR Model Input Switch` | 1 / 2 | `MODEL` · `STRING` |
| [🔀 CR Switch Model and CLIP](docs-cn/ports-18.md#node-173) | `CR Switch Model and CLIP` | 5 / 0 | `MODEL` · `CLIP` · `STRING` |
| [🔀 CR Text Input Switch](docs-cn/ports-18.md#node-174) | `CR Text Input Switch` | 1 / 2 | `STRING` |
| [🔀 CR Text Input Switch (4 way)](docs-cn/ports-18.md#node-175) | `CR Text Input Switch (4 way)` | 1 / 4 | `STRING` |
| [🔀 CR VAE Input Switch](docs-cn/ports-18.md#node-176) | `CR VAE Input Switch` | 1 / 2 | `VAE` · `STRING` |
| [🔂 CR Batch Process Switch](docs-cn/ports-18.md#node-177) | `CR Batch Process Switch` | 1 / 2 | `IMAGE` · `STRING` |
| [🔂 CR Hires Fix Process Switch](docs-cn/ports-18.md#node-178) | `CR Hires Fix Process Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔂 CR Img2Img Process Switch](docs-cn/ports-18.md#node-179) | `CR Img2Img Process Switch` | 1 / 2 | `LATENT` · `STRING` |
| [🔢 CR Index](docs-cn/ports-18.md#node-180) | `CR Index` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Increment](docs-cn/ports-19.md#node-181) | `CR Index Increment` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Multiply](docs-cn/ports-19.md#node-182) | `CR Index Multiply` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Index Reset](docs-cn/ports-19.md#node-183) | `CR Index Reset` | 2 / 0 | `INT` · `STRING` |
| [🔢 CR Trigger](docs-cn/ports-19.md#node-184) | `CR Trigger` | 2 / 0 | `INT` · `BOOLEAN` · `STRING` |
| [🔤 CR Multiline Text](docs-cn/ports-19.md#node-185) | `CR Multiline Text` | 6 / 0 | `*` · `STRING` |
| [🔤 CR Save Text To File](docs-cn/ports-19.md#node-186) | `CR Save Text To File` | 4 / 0 | `STRING` |
| [🔤 CR Split String](docs-cn/ports-19.md#node-187) | `CR Split String` | 1 / 1 | `*` · `STRING` |
| [🔤 CR Text](docs-cn/ports-19.md#node-188) | `CR Text` | 1 / 0 | `*` · `STRING` |
| [🔤 CR Text Concatenate](docs-cn/ports-19.md#node-189) | `CR Text Concatenate` | 0 / 3 | `*` · `STRING` |
| [🔤 CR Text Length](docs-cn/ports-19.md#node-190) | `CR Text Length` | 1 / 0 | `INT` · `STRING` |
| [🔤 CR Text Operation](docs-cn/ports-20.md#node-191) | `CR Text Operation` | 2 / 0 | `*` · `STRING` |
| [🔤 CR Text Replace](docs-cn/ports-20.md#node-192) | `CR Text Replace` | 1 / 6 | `*` · `STRING` |
| [🔤 Text Blacklist](docs-cn/ports-20.md#node-193) | `CR Text Blacklist` | 2 / 1 | `*` · `STRING` |
| [🔧 CR Float To Integer](docs-cn/ports-20.md#node-194) | `CR Float To Integer` | 1 / 0 | `INT` · `STRING` |
| [🔧 CR Float To String](docs-cn/ports-20.md#node-195) | `CR Float To String` | 1 / 0 | `STRING` |
| [🔧 CR Integer To String](docs-cn/ports-20.md#node-196) | `CR Integer To String` | 1 / 0 | `STRING` |
| [🔧 CR String To Boolean](docs-cn/ports-20.md#node-197) | `CR String To Boolean` | 1 / 0 | `BOOLEAN` · `STRING` |
| [🔧 CR String To Combo](docs-cn/ports-20.md#node-198) | `CR String To Combo` | 1 / 0 | `*` · `STRING` |
| [🔧 CR String To Number](docs-cn/ports-20.md#node-199) | `CR String To Number` | 2 / 0 | `INT` · `FLOAT` · `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-comfyroll-customnodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`29` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `2` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
