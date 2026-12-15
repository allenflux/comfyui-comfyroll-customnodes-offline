# Comfyroll Custom Nodes

[简体中文](README.md) · English

## About

Prepare image batches and animations with aspect ratio presets, model and LoRA stacks, branch switches and parameter schedules.

**Features**

- Choose from SDXL, banner and social media aspect ratios
- Swap dimensions, set prescaling and generate latent batches
- Stack LoRAs, ControlNets and multiple upscalers

<details>
<summary>Supported options for common parameters</summary>

- [🔳 CR Aspect Ratio](docs-en/ports-06.md#node-60) · `aspect_ratio`  
  `custom` · `SD1.5 - 1:1 square 512x512` · `SD1.5 - 2:3 portrait 512x768` · `SD1.5 - 3:4 portrait 512x682` · `SD1.5 - 3:2 landscape 768x512` · `SD1.5 - 4:3 landscape 682x512` · `SD1.5 - 16:9 cinema 910x512` · `SD1.5 - 1.85:1 cinema 952x512` · `SD1.5 - 2:1 cinema 1024x512` · `SDXL - 1:1 square 1024x1024` · `SDXL - 3:4 portrait 896x1152` · `SDXL - 5:8 portrait 832x1216` · `SDXL - 9:16 portrait 768x1344` · `SDXL - 9:21 portrait 640x1536` · `SDXL - 4:3 landscape 1152x896` · `SDXL - 3:2 landscape 1216x832` · `SDXL - 16:9 landscape 1344x768` · `SDXL - 21:9 landscape 1536x640`

</details>

<a name="catalog"></a>

[Browse all 199 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Create a latent batch from an aspect ratio preset</summary>

1. Choose an aspect ratio preset.
2. Set portrait or landscape orientation.
3. Specify the batch size.
4. Output an empty latent batch.

Nodes · [🔳 CR Aspect Ratio](docs-en/ports-06.md#node-60)

![Create a latent batch from an aspect ratio preset (Chinese diagram)](docs-cn/art/workflow.svg)

![🔳 CR Aspect Ratio wiring diagram](docs-cn/art/node-060.svg)

</details>

<details>
<summary>Fill a panel by color name</summary>

The named color `teal` fills the panel through the `fill_color` setting.

Example node · [🌁 CR Color Panel](docs-en/ports-11.md#node-110)

![Fill a panel by color name](docs-cn/art/node-110.svg)

</details>

## ComfyUI workflow

[Fill a panel by color name · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/163-cr-color-panel.json)

The preview should measure `80 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-comfyroll-customnodes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🔳 CR Aspect Ratio`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
