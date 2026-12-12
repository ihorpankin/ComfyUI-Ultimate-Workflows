# ComfyUI Ultimate Workflows

Three ComfyUI workflows for keeping several pipelines in one graph, and for sending a picture to and from Photoshop. Each file has one Control panel that switches the pipeline and the prompt source. You type a prompt, or you let a vision model write it, and an optional `key_words` line is joined onto that text. A denoise slider feeds the image pass. An Image Comparer shows the input against the result.

Each file keeps several pipelines for one model on a single canvas, with a Photoshop round trip beside them. Values that have to jump across the graph travel as KJNodes Set/Get names, or as [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) wireless links.

| Workflow | Model | Pipelines | Prompt sources | ControlNet | Photoshop node |
| --- | --- | --- | --- | --- | --- |
| [FLUX](workflows/flux/README.md) | FLUX.1-dev fp8 | text-to-image, image-to-image, upscale, HiRes fix, inpaint | Manual, QwenVL, Ollama, Florence-2 | Union Pro 2.0, two slots, plus the jasperai upscale ControlNet | Wired. The `ps_img` group is muted in the saved file |
| [Qwen](workflows/qwen/README.md) | Qwen-Image 2512 fp8 | text-to-image, image-to-image, upscale | Manual, QwenVL, Ollama | — | On the canvas. Canvas and Mask have no links |
| [Wan 2.2](workflows/wan-2.2/README.md) | Wan 2.2 T2V low-noise 14B fp8, used as an image model | text-to-image, image-to-image, upscale | Manual, QwenVL | — | On the canvas. Canvas and Mask have no links |

![FLUX graph](docs/images/flux/overview.png)

![Qwen graph](docs/images/qwen/overview.png)

![Wan 2.2 graph](docs/images/wan/overview.png)

## Workflows

| | File | Notes |
| --- | --- | --- |
| FLUX | [`workflows/flux/FLUX_Ultimate_Workflow_v1_7.json`](workflows/flux/FLUX_Ultimate_Workflow_v1_7.json) | [What the groups and toggles do](workflows/flux/README.md) |
| Qwen | [`workflows/qwen/QWEN_ULTIMATE_Workflow_v1.json`](workflows/qwen/QWEN_ULTIMATE_Workflow_v1.json) | [What the groups and toggles do](workflows/qwen/README.md) |
| Wan 2.2 | [`workflows/wan-2.2/wan_2.2_ULTIMATE_Workflow_v1_5.json`](workflows/wan-2.2/wan_2.2_ULTIMATE_Workflow_v1_5.json) | [What the groups and toggles do](workflows/wan-2.2/README.md) |

The weight files stay on your machine. Each workflow page lists the filename the loader asks for, the folder under `ComfyUI/models/`, and a Hugging Face link.

## Common requirements

[ComfyUI](https://github.com/comfyanonymous/ComfyUI) and [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager). The files are frontend workflows, format 0.4. FLUX and Qwen were saved in frontend 1.38.13. Wan 2.2 was saved in frontend 1.36.14. Qwen and Wan 2.2 keep their checkpoint loaders inside a subgraph, which needs a ComfyUI build that opens format 0.4 subgraphs.

Custom nodes, from `cnr_id` and `aux_id` stored on the nodes. `comfy-core` is ComfyUI itself.

| Pack | ids in the files | Used for | GitHub |
| --- | --- | --- | --- |
| rgthree-comfy | `cnr_id` `rgthree-comfy` on Power Lora Loader, Any Switch, Image Comparer, Seed. Fast Groups Muter, Fast Groups Bypasser, Mute / Bypass Repeater, and Mute / Bypass Relay are the same pack (the node titles end in `(rgthree)`) | Control panel, prompt switch, comparer, LoRA loader, seed | [rgthree/rgthree-comfy](https://github.com/rgthree/rgthree-comfy) |
| ComfyUI-KJNodes | `cnr_id` `comfyui-kjnodes`. `WanVideoNAG` `aux_id` is `kijai/ComfyUI-KJNodes`. `ImageResizeKJv2`, `ColorMatch`, and `ImageCropByMask` store `aux_id` `aining2022/ComfyUI_Swwan` | Set/Get, resize, color match, WanVideoNAG, crop-by-mask | [kijai/ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) |
| cg-use-everywhere | `cnr_id` `cg-use-everywhere` | Anything Everywhere wireless links (`extra.ue_links`) | [chrisgoringe/cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) |
| ComfyUI-QwenVL | `cnr_id` `ComfyUI-QwenVL` | `AILab_QwenVL` | [1038lab/ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL) |
| comfyui-ollama | `cnr_id` `comfyui-ollama` | `OllamaConnectivityV2`, `OllamaOptionsV2`, `OllamaGenerateV2` on FLUX and Qwen | [stavsap/comfyui-ollama](https://github.com/stavsap/comfyui-ollama) |
| ComfyUI_Comfyroll_CustomNodes | `cnr_id` `ComfyUI_Comfyroll_CustomNodes` | `CR Text`, `CR Text Concatenate` (`key_words`) | [Suzie1/ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) |
| comfyui-mixlab-nodes | `cnr_id` `comfyui-mixlab-nodes` | `FloatSlider` denoise | [shadowcz007/comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) |
| comfyui_controlnet_aux | `cnr_id` `comfyui_controlnet_aux` | FLUX preprocessors and Pixel Perfect Resolution | [Fannovel16/comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) |
| ComfyUI-Florence2 | `cnr_id` `comfyui-florence2` | FLUX Florence-2 prompt | [kijai/ComfyUI-Florence2](https://github.com/kijai/ComfyUI-Florence2) |
| ComfyUI-Detail-Daemon | `cnr_id` `comfyui-detail-daemon` | FLUX Detail Daemon and Lying Sigma | [Jonseed/ComfyUI-Detail-Daemon](https://github.com/Jonseed/ComfyUI-Detail-Daemon) |
| ComfyUI_UltimateSDUpscale | `cnr_id` `comfyui_ultimatesdupscale`, `aux_id` `ssitu/ComfyUI_UltimateSDUpscale` | Qwen and Wan upscale groups | [ssitu/ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) |
| comfyui-photoshop | no `cnr_id` or `aux_id` on the node | `🔹Photoshop ComfyUI Plugin`, titled `PS (V1 Method)` | [NimaNzrii/comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) |

Which file uses which pack is on that workflow’s page. Install the packs that file lists. A node recorded with `aux_id` `aining2022/ComfyUI_Swwan` is still a KJNodes type (`ImageResizeKJv2`, `ColorMatch`, `ImageCropByMask`); the install that matches `cnr_id` `comfyui-kjnodes` is kijai’s repo.

## Ollama

FLUX and Qwen can write the prompt with a local Ollama server. Wan 2.2 has no Ollama nodes; its vision path is `AILab_QwenVL` inside ComfyUI.

The connectivity node is saved as:

| Widget | Saved value |
| --- | --- |
| URL | `http://127.0.0.1:11434` |
| Model | `qwen3-vl:4b` |
| Keep alive | `0` minutes |

1. Install [Ollama](https://ollama.com) and start it. The default listen address is `http://127.0.0.1:11434`.
2. Pull the vision model the node asks for:

```bash
ollama pull qwen3-vl:4b
```

3. On the Control panel, enable `ollama_pr`. The generate node sends the image and a system prompt, and the string is published for the CLIP encode. `OllamaOptionsV2` is on the canvas in both files. Its output has no link to `OllamaGenerateV2`.

## Photoshop

All three graphs include **PS (V1 Method)** (`🔹Photoshop ComfyUI Plugin`). Outputs on the node are Canvas, Mask, Slider, Seed, `+`, `-`, W, and H.

1. Install the custom node from [NimaNzrii/comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop).
2. Install the Photoshop panel. That repo ships a `.ccx` and points at the ZXP/UXP installer. The plugin’s readme lists Photoshop 2022 or newer for the panel.
3. Start ComfyUI, open the panel in Photoshop, and point it at your ComfyUI address.

Wiring in the saved files:

- **FLUX.** Canvas and Mask are the second inputs of the image and mask switches, behind Load Image. The `ps_img` group is muted. Enable `ps_img` on `IMAGE_Sorce` to make the plugin the live source.
- **Qwen and Wan 2.2.** The node sits in the `img_img` group and is unmuted. Canvas and Mask have no links. Load Image is the picture connected to Image Resize. To use the plugin, connect Canvas to that resize input.

The plugin repo also ships its own example workflow. These graphs use the models on each workflow page.

## Installation

1. Install ComfyUI and ComfyUI Manager.
2. Install the packs in the table above for the workflow you are opening (Manager → Install Custom Nodes, or clone each repo into `custom_nodes`).
3. Download the models listed on that workflow’s page into the folders in its table.
4. Restart ComfyUI.
5. Load the JSON. Drag it onto the canvas, or use the Load button.
6. If the menu reports missing nodes, use Manager → Install Missing Custom Nodes, then reload.

Load Image widgets point at files from the machine that saved the graph (`1d3827825ba942e0dcf63f15ec1c467e.jpg` on FLUX, `6d7d63deda95161d7c4590566e7ee097.jpg` on Qwen, `pasted/image (2).png` on Wan). Choose a local file before you queue.

## Author

**Ihor Pankin** — AI artist and ComfyUI workflow specialist.

[linkedin.com/in/ihorpankin](https://www.linkedin.com/in/ihorpankin)

## License

This repository is [MIT](LICENSE). The workflow JSON and these notes are what that license covers.

Model weights are separate. They keep the license on each model card. FLUX.1-dev, including the fp8 UNET, is published under the Black Forest Labs [FLUX.1-dev Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md). The Union ControlNet and the jasperai upscaler cards point at that same license.
