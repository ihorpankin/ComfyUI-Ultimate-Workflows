# Wan 2.2 Ultimate Workflow

Wan 2.2 T2V low-noise 14B, fp8, used as an image model. One graph holds text-to-image, image-to-image, and Ultimate SD Upscale. The Control panel switches those three purple groups and switches the prompt between QwenVL inside ComfyUI and a manual box. The UNET, `umt5_xxl_fp16`, and `wan_2.1_vae` live in a subgraph named `wan2.2_low_noise`.

The file is a ComfyUI frontend workflow (format 0.4): **60 nodes**, **49 links**, **13 groups**, plus that subgraph. Saved in frontend 1.36.14.

[Load the workflow](wan_2.2_ULTIMATE_Workflow_v1_5.json) · [All three workflows](../../README.md)

![Full graph](../../docs/images/wan/overview.png)

## What it does

Group `wan2.2` holds the subgraph. Its outputs are MODEL, CLIP, and VAE. A Power Lora Loader on that pair has one row turned **on**: the Seko V2.0 low-noise 4-step LoRA at strength **1**. Anything Everywhere publishes the LoRA model and the VAE. CLIP is wired straight into the positive and negative encodes.

Both generate groups encode the resized picture and sample with the same chain: WanVideoNAG, `ModelSamplingSD3` at shift **1**, KSampler at **4** steps, cfg **1**, `euler`, `beta`. Text-to-image denoises at **1**. Image-to-image denoises from the slider. There is no empty-latent node in this file. The upscale group is Ultimate SD Upscale with `4x-ClearRealityV1.pth`.

An Any Switch reads `IMG_UP`, `IMG_TO_IMG`, then `TXT_TO_IMG`. Image Comparer image B and Save Image (prefix `ComfyUI`) take that switch. Comparer image A is the resized input, slide mode. ColorMatch (`hm-mvgd-hm`, strength 1) matches the switch output to the input and sends that to Preview Image. The group titles around that match are `base collor` and `Mach_collor`.

## Control panel

Two Fast Groups Muter nodes, the denoise slider, an rgthree Seed, and the `key_words` box. Both muters are **always one**.

![Control panel](../../docs/images/wan/control-panel.png)

| Title on the node | Match | Groups it hits |
| --- | --- | --- |
| `workflow` | color purple, title filter empty, sort alphanumeric, always one | `wan_2.2_img_to_img`, `wan_2.2_txt_to_img`, `wan2.2_upscale` |
| `prompt` | any color, title contains `pr`, sort alphanumeric, always one | `Manual_pr`, `QwenVL_pr` |

This file has no `ollama_pr` group and no Ollama nodes.

There is no image-source muter. Load Image and the Photoshop node both sit in `img_img`.

The denoise slider is titled `denoise_Img to_img`. Saved value **0.319**, minimum about **0.00068**, maximum **1**, step **0.001**. It is Set as `Denoise`. The image-to-image KSampler and Ultimate SD Upscale read that name. The text-to-image KSampler keeps denoise **1** on its own widget.

The Seed node is titled `Seed` and saved at **-1**. It is Set as `seed`. All three pipelines have a Get named `seed` (image-to-image and text-to-image connect it to the KSampler; upscale connects it to Ultimate SD Upscale).

`key_words_(if_you_nee_it)` is a CR Text, Set as `key_words ` (trailing space in the name). CR Text Concatenate places keywords first and the prompt second. The separator widget is empty. The box is empty in the saved file.

### What the file opens on

- Pipeline: `wan_2.2_img_to_img` unmuted. `wan_2.2_txt_to_img` and `wan2.2_upscale` muted.
- Prompt: `QwenVL_pr` unmuted. `Manual_pr` muted.

## Groups

| Group | Role | Saved |
| --- | --- | --- |
| `wan2.2` | Subgraph `wan2.2_low_noise`, Power Lora Loader, wireless model and VAE | on |
| `clip` | Positive and negative CLIP encodes, keyword concatenate, preview | on |
| `QwenVL_pr`, `Manual_pr` | Prompt sources | QwenVL on, manual muted |
| `img_img` | Load Image and the Photoshop node | Load Image is the connected source |
| `Group` (gold) | Resize, Set `IMAGE` | on |
| `wan_2.2_img_to_img` | WanVideoNAG, shift, KSampler, VAE encode/decode, Set `IMG_TO_IMG` | on |
| `wan_2.2_txt_to_img` | The same chain, denoise 1, Set `TXT_TO_IMG` | muted |
| `wan2.2_upscale` | `4x-ClearRealityV1`, Ultimate SD Upscale, Set `IMG_UP` | muted |
| `final_image`, `base collor`, `Mach_collor` | Switch, comparer inputs, ColorMatch | on |
| `Control` | The two muters, slider, seed, keywords | on |

## Sampling

Shared model path for both generate groups: Power Lora Loader → WanVideoNAG → ModelSamplingSD3 shift **1** → KSampler. Latent is a VAE encode of the resized image.

WanVideoNAG widgets on both groups: scale **11**, alpha **0.25**, tau **2.5**, input type `default`.

| | Image to image | Text to image | Upscale |
| --- | --- | --- | --- |
| Saved | unmuted | muted | muted |
| Steps / cfg / sampler / scheduler | **4** / **1** / `euler` / `beta` | **4** / **1** / `euler` / `beta` | **4** / **1** / `euler` / `beta`, upscale by **2** |
| Denoise | widget **0.34**, input linked to `Denoise` (slider **0.319**) | widget **1**, no denoise link | widget **0.07**, input linked to `Denoise` |
| Seed | Get `seed` | Get `seed` | Get `seed` |

Upscale tile size is **2048×2048**, seam fix mode `None`. The upscale model loader is `4x-ClearRealityV1.pth`.

![Image-to-image group](../../docs/images/wan/img-to-img.png)

That screenshot is the unmuted `wan_2.2_img_to_img` group: WanVideoNAG, shift 1.00, KSampler at 4 steps, cfg 1, euler, beta, VAE encode and decode, `Set_IMG_TO_IMG`, `Get_seed`, and `Get_Denoise`.

## Prompt

The positive CLIP encode’s text input is the concatenate output. The widget on that encode still says `girl`. The negative encode’s widget is an empty string.

**QwenVL** (unmuted). `AILab_QwenVL`: `Qwen3-VL-4B-Instruct`, `8-bit (Balanced)`, attention `auto`, preset `🖼️ Simple Description`, `max_tokens` **124**, keep model loaded **off**, seed fixed. The system text asks for one English prompt under **100** words and addresses a Flux model. It asks for subject, environment, lighting, camera, and style. The picture is resized to width **512**, height **0**, nearest-exact, method `resize`, divisible by **15**. The caption is broadcast into the concatenate.

**Manual** (muted):

> A fierce woman with wavy brown hair leans against a cluttered workshop bench, gripping a bicycle frame while smoking—a cigarette dangling from her lips—against industrial backdrop of tools, spare wheels, and rusted metal. Soft natural light filters through dusty windows, highlighting sweat-slick skin and denim jeans as she stares defiantly at the viewer. The scene pulses with gritty realism: raw labor meets rebellious grace beneath warm, cinematic tones.

## Image source

Load Image is connected to Image Resize. The saved widget is `pasted/image (2).png`.

Resize widgets: width **0**, height **1024**, lanczos, method `resize`, anchor `center`, divisible by **1**, device `cpu`. Height is fixed and width follows the picture. The resized image is Set as `IMAGE`.

The Photoshop node in `img_img` is unmuted. Its Canvas and Mask outputs have no links.

## Models

Loader widgets are the filenames below. On the subgraph, the VAE `properties.models` hint points at the Wan 2.1 VAE file. The CLIP and UNET hints still list Qwen-Image files (`qwen_2.5_vl_7b_fp8_scaled.safetensors` and `qwen_image_fp8_e4m3fn.safetensors`). The widgets on those two loaders are `umt5_xxl_fp16.safetensors` and `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors`. Use the widgets.

| Role | Filename the loader expects | Folder | Download |
| --- | --- | --- | --- |
| UNET | `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors`, weight dtype `default` | `models/diffusion_models` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/blob/main/split_files/diffusion_models/wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors) |
| CLIP | `umt5_xxl_fp16.safetensors`, type `wan`, device `default` | `models/text_encoders` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors) |
| VAE | `wan_2.1_vae.safetensors` | `models/vae` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/vae/wan_2.1_vae.safetensors) |
| LoRA | `WAN\Wan2.2-T2V-4steps-lora-Seko-V2.0-low_noise_model.safetensors`, on, strength **1** | `models/loras/WAN/` | [lightx2v/Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning/blob/main/Wan2.2-T2V-A14B-4steps-lora-rank64-Seko-V2.0/low_noise_model.safetensors), file `low_noise_model.safetensors` in `Wan2.2-T2V-A14B-4steps-lora-rank64-Seko-V2.0`. Save it under the loader name above. The backslash is the `WAN` subfolder. |
| Upscale | `4x-ClearRealityV1.pth` | `models/upscale_models` | [Lachter0808/4x-ClearRealityV1](https://huggingface.co/Lachter0808/4x-ClearRealityV1/blob/main/4x-ClearRealityV1.pth) |
| Qwen3-VL-4B-Instruct | chosen inside `AILab_QwenVL` | downloaded by ComfyUI-QwenVL | [Qwen/Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |

## Custom nodes

| Pack | Nodes in this file | Version string stored on the nodes |
| --- | --- | --- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Fast Groups Muter, Any Switch, Image Comparer, Seed, Power Lora Loader | `42e73c3c48e8268129a6a1ea6d9766913bfc5435`, `8ff50e4521881eca1fe26aec9615fc9362474931`, `1.0.2512112053` |
| [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Set/Get, `ImageResizeKJv2`, `ColorMatch`, `WanVideoNAG` | WanVideoNAG `f7eb33abc80a2aded1b46dff0dd14d07856a7d50` with `aux_id` `kijai/ComfyUI-KJNodes`. Resize `06a60ac3fec854909f35aba20aa5be39ff59a6e3` and ColorMatch `422e10c846768faf26197e8d2b44ceddec736df2` store `aux_id` `aining2022/ComfyUI_Swwan` |
| [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) | Anything Everywhere | `f72d23a7060db657a2775c4dd1f1a85a3efcf5a8` |
| [ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL) | `AILab_QwenVL` | `4af890e8ef5bcf4e27a609e213e742ddde73f4e2` |
| [ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) | `CR Text`, `CR Text Concatenate` | `d78b780ae43fcf8c6b7c6505e6ffb4584281ceca` |
| [comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) | `FloatSlider` | `b2bb1876def6330fccf1e03cc69d2166cae7bedb` |
| [ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) | `UltimateSDUpscale` | `1.2.2`, `aux_id` `ssitu/ComfyUI_UltimateSDUpscale` |
| [comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) | `🔹Photoshop ComfyUI Plugin` | no `cnr_id` in the file |

The subgraph loaders record `comfy-core` 0.3.36 (VAE) and 0.3.51 (CLIP and UNET). The subgraph node on the canvas records 0.3.56.

## Tips

- Open the `wan2.2` group and the `wan2.2_low_noise` subgraph to set the checkpoint. Trust the loader widgets for the UNET and CLIP names. The extra model hints on those two nodes still name Qwen-Image files.
- Text-to-image starts from a VAE encode of the input and denoises at 1. It uses the picture for shape and as the latent, at full denoise.
- With upscale unmuted, its denoise input follows the slider (saved at 0.319). The node’s own denoise widget stays 0.07.
- The keyword Get is named `key_words ` with a trailing space. The concatenate separator is empty.
- The QwenVL instruction in this file still says it is writing a Flux prompt.
- Load Image points at `pasted/image (2).png`. Pick a file on your machine.
- This graph has no Ollama nodes. The vision prompt is `AILab_QwenVL`.
- Setup shared with the other workflows is on the [repo readme](../../README.md).

## Screenshots

| | |
| --- | --- |
| Full graph | ![Full graph](../../docs/images/wan/overview.png) |
| Control panel | ![Control panel](../../docs/images/wan/control-panel.png) |
| Image-to-image | ![Image-to-image](../../docs/images/wan/img-to-img.png) |
