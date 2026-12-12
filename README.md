# PS FLUX Ultimate Workflow 4.1

ComfyUI workflow for artists working in Photoshop. It switches text-to-image, image-to-image, and upscale from one control panel, drives FLUX.1-dev with two Union ControlNet slots, and writes a prompt from the picture with a vision model.

![Overview of the full graph: model, prompt, ControlNet, samplers, and the Photoshop input](docs/images/workflow-overview.png)

The file is a ComfyUI frontend workflow (format 0.4): **127 nodes**, **121 links**, **28 groups**.

[Load the workflow](workflows/PS_FLUX_Ultimate_WorkFlow_4_1.json) · [Models and folders](docs/models.md) · [License](LICENSE)

## What it is for

Built for artists' work, and for doing that work inside Photoshop. You send the canvas (or a still image) in, pick a pipeline, optionally lock the result to the picture with ControlNet, and queue. Prompt text can be written by hand or generated after the graph looks at the image.

The round trip uses the [comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) node. A normal Load Image node is the other input, so the same graph runs with or without Photoshop open.

## Features

- **FLUX.1-dev fp8** UNET, DualCLIP (zer0int GmP ViT-L text encoder + `t5xxl_fp16`), and the FLUX `ae` VAE.
- **Power Lora Loader** (rgthree) on that base. Three public LoRAs are listed and switched off. Private work LoRAs are not in the published file.
- **Three pipelines**, toggled from the Control panel: text-to-image, image-to-image, and upscale. The saved file opens on image-to-image.
- **Two ControlNet slots**, both loading Shakker-Labs FLUX.1-dev-ControlNet-Union-Pro-2.0. Each slot has Canny, LineArt, Depth Anything V2, and DWPose preprocessors, plus Set Union ControlNet Type set to `auto`.
- **Upscale** through jasperai’s Flux.1-dev ControlNet Upscaler.
- **Prompt source switch**: Qwen3-VL-4B-Instruct, Florence-2-large, or a manual box.
- **Denoise slider** (mixlab FloatSlider) for image-to-image.
- **Optional sampler modifiers**: Detail Daemon, Lying Sigma, and Multiply Sigmas.
- **KJNodes Set/Get** for the values that jump across the graph (model, clip, vae, image, mask, size, prompt, conditioning).
- **Image Comparer** (rgthree), slide mode, input against the image-to-image result.

## How pipeline switching works

The Control group is a row of rgthree **Fast Groups Muter** nodes and one **Fast Groups Bypasser**. Each one filters groups by color and, where set, by title. Every one of them has `toggleRestriction` set to **always one**, so one choice in that row stays on.

![Control panel: pipeline, denoise, prompt, ControlNet, and the detail-enhancer toggles, with the Image Comparer](docs/images/control-panel.png)

The blue panel in that screenshot is still labeled `Controlnet_1`. In this file it is titled `detail_enhancer`. It switches Detail Daemon, Lying Sigma, and Multiply Sigmas. It does not select a ControlNet.

| Panel title | Node | Which groups it hits | What you are choosing |
| --- | --- | --- | --- |
| `pipeline` | Fast Groups Bypasser | Red groups | `text_to_img`, `img_to_img`, `Upscale` |
| `IMAGE_Sorce` | Fast Groups Muter | Pale-blue groups whose title contains `img` | `load_img` or `ps_img` |
| `prompt` | Fast Groups Muter | Pale-blue groups whose title contains `pr` | `QwenVL_pr`, `Florence2Run_pr`, `Manual_pr` |
| `Controlnet_enable` | Fast Groups Muter | Green groups | `base`, `Control_Net_1`, `Control_Net_2` |
| `Controlnet_model_1` | Fast Groups Muter | Pale-blue groups whose title contains `CN1` | Canny, LineArt, Depth Anything V2, or DWPose on slot 1 |
| `Controlnet_model_2` | Fast Groups Muter | Pale-blue groups whose title contains `CN2` | The same four preprocessors on slot 2 |
| `detail_enhancer` | Fast Groups Muter | Blue groups | `Detail Daemon Sampler`, `Lying Sigma Sampler`, `Multiply Sigmas (stateless)` |

`IMAGE_Sorce` sits in the `input` group, next to the two image sources. The other panels are in `Control`.

Bypass (the pipeline row) skips the sampler in the groups that are off and leaves the wires in place. Mute (the other rows) turns the nodes in those groups off. Titles are matched as substrings, which is why the prompt groups end in `_pr` and the preprocessor groups end in `_CN1` or `_CN2`. The canvas title of slot 1’s main group is `conrolnet`.

The denoise control is not a muter. It is a FloatSlider titled `denoise_Img to_img` (minimum about 0.0007, maximum 1, step 0.001). The saved value is **0.514**. A Set/Get pair named `Denoise` feeds the image-to-image Basic Scheduler.

### What the file opens on

- Pipeline: `img_to_img` active. `text_to_img` and `Upscale` bypassed.
- Image: Load Image active. The Photoshop node is muted.
- Prompt: `QwenVL_pr` active. Florence-2 and manual bypassed.
- Conditioning: green switch on `Control_Net_1` (`Set_positive_cn_1` active). `base` and `Control_Net_2` muted.
- Slot 1 preprocessor: LineArt. Slot 2’s preprocess, apply, and `Set_positive_cn_2` nodes are muted with that group.
- Detail enhancer (`detail_enhancer`): Lying Sigma on. Detail Daemon and Multiply Sigmas muted.

## Models and sampling

`FP8_base` loads the checkpoint and publishes it with KJNodes:

| Loader | Saved value |
| --- | --- |
| UNETLoader | `flux1-dev-fp8.safetensors`, weight dtype `default` |
| DualCLIPLoader | `ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors` + `t5xxl_fp16.safetensors`, type `flux` |
| VAELoader | `ae.safetensors` |
| Power Lora Loader | See [optional LoRAs](docs/models.md#optional-loras). All entries are off. |

Set nodes in that group: `MODEL`, `CLIP`, `VAE`.

![FP8 base, the prompt encode, and ControlNet slot 1](docs/images/base-prompt-controlnet.png)

The three named rows in the LoRA loader are the public entries kept in the file. The blank rows are where private work LoRAs were removed from this screenshot. Download paths are in [docs/models.md](docs/models.md).

Sampling values saved on the nodes:

| | Text to image | Image to image | Upscale |
| --- | --- | --- | --- |
| Latent | Empty SD3 latent **640×1072**, batch 1, wired to the sampler | VAE-encode of the input image, wired | VAE-encode of the input image, wired |
| ModelSamplingFlux | max shift 1.15, base shift 0.40, 640×1072 | 1.15 / 0.40 / 640×1072, wired | 1.15 / **0.50** / 640×1072, wired into the upscale guider |
| Sampler select | `deis`. That selector’s output is not connected; the sampler node’s sampler input is empty | `deis`, connected | `euler`, connected |
| Scheduler | `simple`, 30 steps, denoise 1. That scheduler’s sigma output is not connected. The sampler’s sigma input comes from Multiply Sigmas | `simple`, 30 steps, denoise from the slider, connected | `simple`, 25 steps, denoise 1, connected |
| Flux Guidance | widget **3.5**. The conditioning input on that node is not linked | **3.5** on the shared prompt encode, then the conditioning switch | **2**, after the upscale ControlNet, connected |

A note on the text-to-image and image-to-image groups says the reference sampling implementation adjusts shift from the resolution, and that you can bypass the ModelSamplingFlux node (Ctrl-B) if you do not want that.

The input image is resized by **Image Resize (KJNodes)** before it is published: width **1024**, height **0** (keep proportion), Lanczos, divisible by **15**, device `cpu`. Width, height, image, and mask are then Set for the rest of the graph.

## ControlNet

Both slots load the same Union Pro 2.0 file and set the union type to `auto`. Pixel Perfect Resolution (resize mode **Just Resize**) drives each AIO Preprocessor. The preprocessors are CannyEdge, LineArt, DepthAnythingV2, and DWPreprocessor. An Any Switch passes the one preprocessor group that is unmuted. Apply ControlNet on each slot is saved at strength **0.70**, start **0**, end **0.70**. Negative prompts on these encodes are empty.

Slot 1 (`conrolnet`) applies ControlNet to the Flux Guidance conditioning (guidance **3.5**) and Sets `positive_cn_1`.

Slot 2 (`Control_Net_2`) is the whole second stack. Its Apply ControlNet takes **slot 1’s positive** as its positive input, so slot 2 is stacked on slot 1. It Sets `positive_cn_2`.

![ControlNet slot 2: the same four preprocessors, Union type auto, apply at 0.70](docs/images/controlnet-slot-2.png)

The green `Controlnet_enable` panel picks which conditioning name is allowed to publish:

- `base` — Flux Guidance only, Set name `positive`. No ControlNet.
- `Control_Net_1` — the small green group that Sets `positive_cn_1`. Slot 1’s preprocess and apply nodes stay in the pale-blue `conrolnet` group, so they still run.
- `Control_Net_2` — the whole slot 2 group, including the stacked apply and `positive_cn_2`.

The image-to-image guider reads an Any Switch of `positive` and `positive_cn_1`. The saved file matches that wiring: `Set_positive_cn_1` is active and `Set_positive_cn_2` is muted, so slot 1 is what reaches the sampler.

Slot 2 still writes `positive_cn_2`, and there is no Get for that name. Turning the green panel to `Control_Net_2` unmutes that group and mutes `positive_cn_1`. The guider switch will not see the stacked result until you add a KJNodes Get named `positive_cn_2` and connect it to that Any Switch.

### Upscale ControlNet

The Upscale group loads `FLUX\jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors` and applies it with **ControlNetApplySD3** (strength **1**, start **0**, end **0.728**), then Flux Guidance at **2**. The positive prompt box in that group is empty in the saved file. A note on the canvas says that lowering `end_percent` on that apply adds more detail. The upscaler expects the control image to be the image you want enlarged; size the picture before this pass.

![Image-to-image sampler and the upscale group](docs/images/img2img-and-upscale.png)

### Optional sampler modifiers

Detail Daemon, Lying Sigma, and Multiply Sigmas sit in their own blue groups and are toggled by the panel titled `detail_enhancer`. Saved parameters stay on the nodes (Multiply Sigmas factor **0.96**, start 0, end 1). This file leaves Lying Sigma active and mutes the other two. Multiply Sigmas’ output is still wired to the **text-to-image** sampler’s sigma input, and that node is muted. Its own sigma input is unconnected, as are the inputs on Detail Daemon and Lying Sigma. The image-to-image sampler reads sigmas from its own Basic Scheduler. Connect a scheduler (or the previous sampler) when you enable one of those groups.

## Auto prompting

Three groups, one of them live at a time:

![QwenVL, Florence-2, and the manual prompt](docs/images/prompt-sources.png)

**QwenVL** (`AILab_QwenVL` from ComfyUI-QwenVL). Saved model `Qwen3-VL-4B-Instruct`, quantization `None (FP16)`, attention `auto`, preset `Simple Description`, `max_tokens` **64**, `keep_model_loaded` **off**. The custom system prompt on the node asks for one detailed English prompt for FLUX, under 150 words, covering subject, environment, lighting, camera, and style. The caption is Set as `PR_QwenVl`. A Preview Any node shows the text.

`keep_model_loaded` is off, so the vision model can be released after the caption is written and before the FLUX sampler runs. If you already run that model as its own process, mute `QwenVL_pr` and `Florence2Run_pr` and paste the caption into **Manual prompt**.

**Florence-2** (`Florence2ModelLoader` + `Florence2Run`). Saved model `Florence-2-large`, precision `fp16`, attention `sdpa`, task `detailed_caption`. The caption is Set as `PR_Florance2` (spelled that way on the Set node).

**Manual** is a multiline primitive, Set as `PR_Manual`.

The Prompt group Gets all three strings and passes them through an Any Switch in this order: Florence-2, Qwen, manual. CLIP Text Encode (the shared positive) reads that switch. Flux Guidance 3.5 sits on the encode. The small green `base` group is the Set for the unguided `positive` conditioning.

## Requirements

ComfyUI with the Flux nodes used here: `UNETLoader`, `DualCLIPLoader`, `ModelSamplingFlux`, `FluxGuidance`, `SamplerCustomAdvanced`, `SetUnionControlNetType`, `ControlNetApplyAdvanced`, `ControlNetApplySD3`. The workflow metadata records `comfy-core` **0.3.14**. Some core nodes also store a frontend `ver` of **0.6.0**.

Custom nodes, from each node’s `cnr_id` and from `extra.node_versions` in the file:

| Pack | Used for | GitHub |
| --- | --- | --- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Power Lora Loader, Fast Groups Muter, Fast Groups Bypasser, Any Switch, Image Comparer | `rgthree-comfy` |
| [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) | AIO Preprocessor, Pixel Perfect Resolution | `comfyui_controlnet_aux` |
| [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Set/Get, Image Resize | `comfyui-kjnodes` |
| [ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL) | `AILab_QwenVL` | `ComfyUI-QwenVL` |
| [ComfyUI-Florence2](https://github.com/kijai/ComfyUI-Florence2) | Florence-2 loader and run | `comfyui-florence2` |
| [ComfyUI-Detail-Daemon](https://github.com/Jonseed/ComfyUI-Detail-Daemon) | Detail Daemon, Lying Sigma, Multiply Sigmas | `comfyui-detail-daemon` |
| [comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) | FloatSlider | `comfyui-mixlab-nodes` |
| [comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) | `🔹Photoshop ComfyUI Plugin` | install from that repo (the node has no `cnr_id` in this file) |
| [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) | Wireless-link metadata stored on the graph (version 7.0.1) | `cg-use-everywhere` |

The named routes you edit are the KJNodes Set/Get nodes. The file also stores cg-use-everywhere link metadata (`extra.ue_links`, `ue_properties` version 7.0.1). Install that pack so ComfyUI can read it. A few of those stored links point at node ids that are no longer in the graph; the KJNodes names above are the routes the groups actually use.

Commits recorded in `extra.node_versions` (the author’s install when the file was saved):

| Pack | Commit or version |
| --- | --- |
| rgthree-comfy | `5d771b8b56a343c24a26e8cea1f0c87c3d58102f` |
| comfyui_controlnet_aux | `1e9eac6377c882da8bb360c7544607036904362c` |
| ComfyUI-KJNodes | `095c8d4b526ba3c1f12fd9dd1d7f3540c6a11358` |
| ComfyUI-Florence2 | `90b012e922f8bb0482bcd2ae24cdc191ec12a11f` |
| ComfyUI-Detail-Daemon | `90e703d3d3f979438471c646a5d030840a2caac3` |
| comfyui-mixlab-nodes | `b2bb1876def6330fccf1e03cc69d2166cae7bedb` |
| comfyui-photoshop | `732c8b4dd1c91765763dbc68dbecb8028f8a95ee` |
| cg-use-everywhere | `ce510b97d10e69d5fd0042e115ecd946890d2079` |
| comfy-core | `0.3.14` |

ComfyUI-QwenVL is on the Qwen node as `cnr_id` and is not listed in `node_versions`. The same metadata lists other packs that were installed beside this graph (GGUF, TeaCache, easy-use, and others). This workflow does not contain nodes from those packs.

Canny, LineArt, Depth Anything V2, and DWPose weights are downloaded by comfyui_controlnet_aux the first time that preprocessor runs.

## Models

Weights are not in this repo. Loaders expect these filenames. Full folder layout, renames, and licenses: [docs/models.md](docs/models.md).

| Role | Filename the loader expects | Folder | Download |
| --- | --- | --- | --- |
| UNET, FLUX.1-dev fp8 | `flux1-dev-fp8.safetensors` | `models/diffusion_models` | [Comfy-Org/flux1-dev](https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors) |
| CLIP-L (GmP, text encoder only) | `ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors` | `models/text_encoders` | [zer0int/CLIP-GmP-ViT-L-14](https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/blob/main/ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors) |
| T5-XXL fp16 | `t5xxl_fp16.safetensors` | `models/text_encoders` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) |
| VAE | `ae.safetensors` | `models/vae` | [black-forest-labs/FLUX.1-dev `ae.safetensors`](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/ae.safetensors) (gated). Same file on [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors). Ungated copy: [ffxvs/vae-flux](https://huggingface.co/ffxvs/vae-flux/blob/main/ae.safetensors) |
| ControlNet, both slots | `Shakker-LabsFLUX.1-dev-ControlNet-Union-Pro-2.0.safetensors` | `models/controlnet` | [Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0) — rename `diffusion_pytorch_model.safetensors` to the filename above. One copy serves both loaders. |
| Upscale ControlNet | `FLUX/jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors` | `models/controlnet/FLUX` | [jasperai/Flux.1-dev-Controlnet-Upscaler](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler) — rename `diffusion_pytorch_model.safetensors` to `jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors` |
| Qwen3-VL-4B-Instruct | chosen inside the Qwen node | downloaded by ComfyUI-QwenVL | [Qwen/Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |
| Florence-2-large | `Florence-2-large` in the loader | downloaded by ComfyUI-Florence2 | [microsoft/Florence-2-large](https://huggingface.co/microsoft/Florence-2-large) |

The ControlNet and upscaler widgets store Windows paths (`FLUX\...`). ComfyUI reads that as a subfolder. On a loader that does not, change the widget to `FLUX/jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors`.

Optional LoRAs already in the loader, all **off**: [Dever Flux Enhancer](https://civitai.com/models/658922/flux-image-enhancer-by-dever) (`FLUX/Dever_Flux_Enhancer.safetensors`), Organic Sauce (`Organic Sauce - FLUX.safetensors`), and Gothic Oil Painting (`gopFLUX.safetensors`). The graph runs with the loader empty.

## Installation

1. Install [ComfyUI](https://github.com/comfyanonymous/ComfyUI) and [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager).
2. Install the packs in the table above (Manager → Install Custom Nodes, or clone each repo into `custom_nodes`).
3. Download the models into the folders in the table. Preprocessor weights can wait until the first run.
4. Restart ComfyUI.
5. Load [`workflows/PS_FLUX_Ultimate_WorkFlow_4_1.json`](workflows/PS_FLUX_Ultimate_WorkFlow_4_1.json). Drag it onto the canvas, or use the Load button.
6. If the menu reports missing nodes, use Manager → Install Missing Custom Nodes, then reload.

## Usage

1. Pick an image source on `IMAGE_Sorce`.
   - `load_img`: the Load Image node. The saved widget points at `pasted/image (1).png`, which will not be on your machine. Choose a file.
   - `ps_img`: the Photoshop node. See below.
2. Pick a prompt source on `prompt` (`QwenVL_pr`, `Florence2Run_pr`, or `Manual_pr`). For Qwen or Florence, queue once and read the preview text before you rely on it. `max_tokens` on Qwen is 64 in the saved node.
3. Pick a pipeline on `pipeline`. Image-to-image is the one left active in the file. Set the denoise slider for that pass (saved at 0.514).
4. Pick conditioning on `Controlnet_enable`.
   - `base` for prompt only.
   - `Control_Net_1` for a single Union ControlNet. Choose the preprocessor on `Controlnet_model_1`.
   - `Control_Net_2` for slot 2 stacked on slot 1. Choose slot 2’s preprocessor on `Controlnet_model_2`. The saved file has this group muted. Wire a Get for `positive_cn_2` into the guider switch if you want the sampler to use that output (see [ControlNet](#controlnet)).
5. Optional: on the blue `detail_enhancer` panel, enable Detail Daemon, Lying Sigma, or Multiply Sigmas. The saved choice is Lying Sigma.
6. Queue. Image-to-image publishes the decode as `IMAGE_FIN`. The Image Comparer is in slide mode: image A is `IMAGE` (the input), image B is `IMAGE_FIN`.
7. Text-to-image and upscale each have their own Save Image node (filename prefix `ComfyUI`). They are bypassed until you enable that pipeline.

## Photoshop

The node in `ps_img` is titled **PS (V1 Method)** (`🔹Photoshop ComfyUI Plugin`). Its **Canvas** and **Mask** outputs are the second inputs of the image and mask Any Switches, behind Load Image. Slider, Seed, `+`, `-`, W, and H on that node are not connected.

1. Install the custom node from [NimaNzrii/comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop).
2. Install the Photoshop panel. That repo ships a `.ccx` and points at the ZXP/UXP installer. The plugin’s own readme lists Photoshop 2022 or newer for the panel.
3. Start ComfyUI, open the panel in Photoshop, and point it at your ComfyUI address (the panel can change port).
4. On `IMAGE_Sorce`, enable `ps_img` so the Photoshop node is the live source. The saved file has it muted.
5. Send the document from the panel. The canvas goes through the same resize (1024 on the long side, Lanczos, divisible by 15) as a loaded file.

The plugin repo also ships an SD1.5 example workflow and checkpoint list. This graph does not use those files. It uses the FLUX models above.

## Screenshots

| | |
| --- | --- |
| Full graph | ![Full graph](docs/images/workflow-overview.png) |
| Base, prompt, ControlNet slot 1 | ![Base, prompt, and slot 1](docs/images/base-prompt-controlnet.png) |
| ControlNet slot 2 | ![Slot 2](docs/images/controlnet-slot-2.png) |
| Qwen, Florence-2, manual | ![Prompt sources](docs/images/prompt-sources.png) |
| Control panel and comparer | ![Control panel](docs/images/control-panel.png) |
| Image-to-image and upscale | ![Image-to-image and upscale](docs/images/img2img-and-upscale.png) |

## Author

**Ihor Pankin** — AI artist and ComfyUI workflow specialist.

[linkedin.com/in/ihorpankin](https://www.linkedin.com/in/ihorpankin)

## License

This repository is [MIT](LICENSE). The workflow JSON and these notes are what that license covers.

Model weights are separate. FLUX.1-dev, the Union ControlNet, and the jasperai upscaler are published under the Black Forest Labs [FLUX.1-dev Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md). The CLIP, T5, VAE mirror, Qwen, and Florence-2 files keep the licenses on their model cards. The optional LoRAs keep the licenses on their Civitai pages.
