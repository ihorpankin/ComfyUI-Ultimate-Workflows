# Models

Filenames below are the widget values in [`workflows/PS_FLUX_Ultimate_WorkFlow_4_1.json`](../workflows/PS_FLUX_Ultimate_WorkFlow_4_1.json). Weights are not part of this repo.

ComfyUI also scans a few legacy folders (`models/unet` for the UNET, `models/clip` for DualCLIP). The folders in this page are the current ones.

Paths stored with a backslash (`FLUX\file.safetensors`) are a subfolder. The graph was saved on Windows. If a loader on your machine does not resolve the backslash, put the file in that subfolder and set the widget to `FLUX/file.safetensors`.

## Folder layout

```text
ComfyUI/models/
  diffusion_models/
    flux1-dev-fp8.safetensors
  text_encoders/
    ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors
    t5xxl_fp16.safetensors
  vae/
    ae.safetensors
  controlnet/
    Shakker-LabsFLUX.1-dev-ControlNet-Union-Pro-2.0.safetensors
    FLUX/
      jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors
  loras/
    Organic Sauce - FLUX.safetensors          (optional, off)
    gopFLUX.safetensors                       (optional, off)
    FLUX/
      Dever_Flux_Enhancer.safetensors         (optional, off)
```

Qwen3-VL and Florence-2 are downloaded by their custom nodes on first run. Preprocessor weights (Canny, LineArt, Depth Anything V2, DWPose) are downloaded by [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) the first time that AIO Preprocessor runs.

## Checkpoints and text encoders

| File | Loader | Source |
| --- | --- | --- |
| `flux1-dev-fp8.safetensors` | UNETLoader, dtype `default` | [Comfy-Org/flux1-dev](https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors). fp8 repack of FLUX.1-dev for ComfyUI. |
| `ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors` | DualCLIPLoader, CLIP slot | [zer0int/CLIP-GmP-ViT-L-14](https://huggingface.co/zer0int/CLIP-GmP-ViT-L-14/blob/main/ViT-L-14-TEXT-detail-improved-hiT-GmP-TE-only-HF.safetensors). Text-encoder-only file. The larger file in that repo also contains the vision tower; this graph asks for the TE-only name. |
| `t5xxl_fp16.safetensors` | DualCLIPLoader, T5 slot, type `flux` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) |
| `ae.safetensors` | VAELoader | Official file: [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/ae.safetensors) (gated; access request on the model card). The same `ae.safetensors` is in [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors). Ungated copy used by a lot of ComfyUI installs: [ffxvs/vae-flux](https://huggingface.co/ffxvs/vae-flux/blob/main/ae.safetensors). |

## ControlNets

Both ControlNet loaders (slot 1 and slot 2) use one file:

`Shakker-LabsFLUX.1-dev-ControlNet-Union-Pro-2.0.safetensors`

Download [diffusion_pytorch_model.safetensors](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0/blob/main/diffusion_pytorch_model.safetensors) from [Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0) and rename it to the loader name. Place it in `models/controlnet` (no extra subfolder). Union type on both Set Union ControlNet Type nodes is `auto`.

Upscale loader:

`FLUX\jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors`

Download [diffusion_pytorch_model.safetensors](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler/blob/main/diffusion_pytorch_model.safetensors) from [jasperai/Flux.1-dev-Controlnet-Upscaler](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler), rename it to `jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors`, and place it in `models/controlnet/FLUX/`.

## Vision models

| Node | Saved choice | Source |
| --- | --- | --- |
| `AILab_QwenVL` | `Qwen3-VL-4B-Instruct`, quantization `None (FP16)` | [Qwen/Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct). ComfyUI-QwenVL downloads the model the node lists. `keep_model_loaded` is off. |
| `Florence2ModelLoader` | `Florence-2-large`, `fp16`, `sdpa` | [microsoft/Florence-2-large](https://huggingface.co/microsoft/Florence-2-large). ComfyUI-Florence2 downloads it when the loader runs. |

## Optional LoRAs

The Power Lora Loader ships with three entries, every one **off**. Nothing here is required to run the graph. Clear the rows if you do not want them.

| Widget path | What it is | Notes |
| --- | --- | --- |
| `FLUX\Dever_Flux_Enhancer.safetensors` | [Flux Image Enhancer by Dever](https://civitai.com/models/658922/flux-image-enhancer-by-dever) | Strength saved at 1. Put the file in `models/loras/FLUX/`. |
| `Organic Sauce - FLUX.safetensors` | Public FLUX style LoRA, filename `Organic Sauce - FLUX.safetensors` | Strength saved at about 0.58. `models/loras/`. |
| `gopFLUX.safetensors` | Gothic Oil Painting Style | Strength saved at about 0.57. `models/loras/`. |

## Licenses

This repo’s workflow and docs are MIT. The weights are not.

- FLUX.1-dev, including the fp8 UNET repack, the Shakker-Labs Union ControlNet (trained on FLUX.1-dev), and the jasperai upscaler: [FLUX.1-dev Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md).
- CLIP-L GmP, T5-XXL, the VAE file, Qwen3-VL, and Florence-2: the license on each model card.
- Optional LoRAs: the license on each Civitai model page.
