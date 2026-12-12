# Qwen Ultimate Workflow

One Qwen-Image graph with a text-to-image pass and two extra passes built on the same Wan 2.2 node layout: image-to-image and Ultimate SD Upscale. The Control panel switches those three purple groups and switches the prompt between manual text, QwenVL inside ComfyUI, and Ollama. The checkpoint, the Qwen 2.5 VL text encoder, and `qwen_image_vae` live in a subgraph.

The file is a ComfyUI frontend workflow (format 0.4): **68 nodes**, **53 links**, **15 groups**, plus one subgraph with the three loaders. Saved in frontend 1.38.13.

[Load the workflow](QWEN_ULTIMATE_Workflow_v1.json) · [All three workflows](../../README.md)

![Full graph](../../docs/images/qwen/overview.png)

## What it does

Group `qwen__2512` holds a subgraph (the definition is named `New Subgraph`) that loads the UNET, CLIP, and VAE. The model output goes through `LoraLoaderModelOnly` with the Qwen-Image Lightning 4-step LoRA at strength **1**, then an empty Power Lora Loader. Anything Everywhere publishes that model, the CLIP, and the VAE.

The live purple group is titled `wan_2.2_txt_to_img`. Its sampler is Qwen-Image: `ModelSamplingAuraFlow` at shift **3.1**, an empty SD3 latent, and a KSampler at **4** steps, cfg **1**, `euler`, scheduler `simple`, denoise **1**. The seed widget on that sampler is `35412938785908` with control after generate `randomize`. The decode is Set as `TXT_TO_IMG`.

The other two purple groups are muted. `wan_2.2_img_to_img` runs the model through `WanVideoNAG`, then `ModelSamplingSD3` at shift **1**, then a KSampler. `wan2.2_upscale` is Ultimate SD Upscale with `4x-ClearRealityV1.pth`. Both take the Qwen-Image model from the same broadcast. This file has no Wan 2.2 UNET loader.

An Any Switch reads `IMG_UP`, `IMG_TO_IMG`, then `TXT_TO_IMG`. Image Comparer image B and Save Image (prefix `ComfyUI`) take that switch. Comparer image A is the resized input, slide mode. ColorMatch (`hm-mvgd-hm`, strength 1) matches the switch output to the input and sends that to Preview Image. The group titles around that match are `base collor` and `Mach_collor`.

## Control panel

Two Fast Groups Muter nodes, the denoise slider, an rgthree Seed, and the `key_words` box. Both muters are **always one**.

![Manual prompt and the Control panel](../../docs/images/qwen/manual-prompt-and-control.png)

| Title on the node | Match | Groups it hits |
| --- | --- | --- |
| `workflow` | color purple, title filter empty, sort alphanumeric, always one | `wan_2.2_img_to_img`, `wan_2.2_txt_to_img`, `wan2.2_upscale` |
| `prompt` | any color, title contains `pr`, sort alphanumeric, always one | `Manual_pr`, `ollama_pr`, `QwenVL_pr` |

There is no image-source muter. Load Image and the Photoshop node both sit in `img_img`.

The denoise slider is titled `denoise_Img to_img`. Saved value **0.577**, minimum about **0.00068**, maximum **1**, step **0.001**. It is Set as `Denoise`. The image-to-image KSampler and Ultimate SD Upscale read that name. The text-to-image KSampler keeps denoise **1** on its own widget.

The Seed node is saved at **-1**. It is Set as `seed`. Image-to-image and upscale read `seed`. The text-to-image KSampler uses the seed widget on that node.

`key_words_(if_you_nee_it)` is a CR Text, Set as `key_words ` (trailing space in the name). CR Text Concatenate places keywords first and the prompt second. The separator widget is empty. The box is empty in the saved file.

### What the file opens on

- Pipeline: `wan_2.2_txt_to_img` unmuted. `wan_2.2_img_to_img` and `wan2.2_upscale` muted.
- Prompt: `ollama_pr` unmuted. `Manual_pr` and `QwenVL_pr` muted.

The manual box is still filled in. It is muted, so the string that runs is the Ollama caption.

## Groups

| Group | Role | Saved |
| --- | --- | --- |
| `qwen__2512` | Subgraph loaders, Lightning LoRA, empty Power Lora Loader, wireless model / CLIP / VAE | on |
| `clip` | Positive and negative CLIP encodes, keyword concatenate, preview | on |
| `Manual_pr`, `QwenVL_pr`, `ollama_pr` | Prompt sources | Ollama on, manual and QwenVL muted |
| `img_img` | Load Image and the Photoshop node | Load Image is the connected source |
| `Group` (gold, next to the image) | Resize to the working size, Set `IMAGE`, preview | on |
| `wan_2.2_txt_to_img` | AuraFlow, empty latent, 4-step KSampler, Set `TXT_TO_IMG` | on |
| `wan_2.2_img_to_img` | WanVideoNAG, shift 1, KSampler, VAE encode/decode, Set `IMG_TO_IMG` | muted |
| `wan2.2_upscale` | `4x-ClearRealityV1`, Ultimate SD Upscale, Set `IMG_UP` | muted |
| `final_image`, `base collor`, `Mach_collor` | Switch, comparer inputs, ColorMatch | on |
| `Control` | The two muters, slider, seed, keywords | on |

A second group titled `Group` (pale blue, near the upscale column) contains no nodes. A canvas note titled `Aspect Ratios` lists sizes for the resize: 1:1 **1328×1328**, 16:9 **1664×928**, 9:16 **928×1664**, 4:3 **1472×1104**, 3:4 **1104×1472**, 3:2 **1584×1056**, 2:3 **1056×1584**.

## Sampling

Text-to-image, unmuted:

| Widget | Saved |
| --- | --- |
| ModelSamplingAuraFlow shift | **3.1** |
| Empty latent | **1328×1328**, batch 1. Width and height inputs are also wired from the resize node, so the latent follows the resized size |
| KSampler | **4** steps, cfg **1**, `euler`, `simple`, denoise **1** |

Image-to-image, muted. Model path: Power Lora Loader → WanVideoNAG → ModelSamplingSD3 → KSampler.

| Widget | Saved |
| --- | --- |
| WanVideoNAG | scale **11**, alpha **0.25**, tau **2.5**, input type `default` |
| ModelSamplingSD3 shift | **1** |
| KSampler | **4** steps, cfg **1**, `euler`, `beta`. Denoise widget **0.34**, input linked to `Denoise` (slider **0.577**). Seed linked to `seed` |
| Latent | VAE encode of the resized image |

Upscale, muted. Ultimate SD Upscale by **2**, **4** steps, cfg **1**, `euler`, `beta`, tile **2048×2048**, seam fix mode `None`. The denoise widget is **0.07** and the denoise input is linked to `Denoise`, so the slider is what that input receives when the group is unmuted. The upscale model is `4x-ClearRealityV1.pth`.

![Ollama prompt, text-to-image, and image-to-image](../../docs/images/qwen/ollama-and-pipelines.png)

The top-right group in that screenshot is `wan_2.2_txt_to_img`: ModelSamplingAuraFlow, the empty latent, the KSampler, VAE Decode, and `Set_TXT_TO_IMG`. The lower group is `wan_2.2_img_to_img` with WanVideoNAG.

## Prompt

The positive CLIP encode’s text input is the concatenate output. The widget on that encode still says `girl`. The negative encode keeps the text on its widget:

> 低分辨率，低画质，肢体畸形，手指畸形，画面过饱和，蜡像感，人脸无细节，过度光滑，画面具有AI感。构图混乱。文字模糊，扭曲

**Ollama** (unmuted). `OllamaConnectivityV2` at `http://127.0.0.1:11434`, model `qwen3-vl:4b`, keep-alive **0** minutes. `OllamaGenerateV2` system text asks for one English prompt under **100** words (the text addresses a Flux model), covering subject, environment, lighting, camera, and style. The user text is `Describe the image in detail.` The string is broadcast into the concatenate. `OllamaOptionsV2` sits in the group. Its output has no link to `OllamaGenerateV2`. The image input is the resized picture, via Anything Everywhere.

**Manual** (muted). The multiline says:

> A striking black and white photograph features a woman with wild, dark curly hair, her face partially hidden by a lifelike black wolf head adorned with sharp teeth and dense, frizzy fur. The wolf’s piercing eyes lock with the viewer, while the woman’s calm gaze adds depth. Stark studio lighting accentuates the intricate textures of the fur and hair against a pure white backdrop, capturing a hauntingly beautiful fusion of human and primal nature.

**QwenVL** (muted). `AILab_QwenVL`: `Qwen3-VL-4B-Instruct`, `8-bit (Balanced)`, attention `auto`, preset `🖼️ Simple Description`, `max_tokens` **124**, keep model loaded **off**, seed fixed. The system text matches the Ollama one (under 100 words). The picture is resized to width **512**, height **0**, nearest-exact, method `resize`, divisible by **15**, before the node.

## Image source

Load Image is connected to Image Resize. The saved widget is `6d7d63deda95161d7c4590566e7ee097.jpg`.

Resize widgets: **1328×1328**, bilinear, method `resize`, anchor `bottom`, divisible by **0**, device `cpu`. The resized image is Set as `IMAGE`.

The Photoshop node in `img_img` is unmuted. Its Canvas and Mask outputs have no links. Slider, Seed, `+`, `-`, W, and H are unconnected on this node in every workflow.

## Models

The loader widgets and the `properties.models` hints agree. Lightning’s hint also stores the download URL.

| Role | Filename the loader expects | Folder | Download |
| --- | --- | --- | --- |
| UNET | `qwen_image_2512_fp8_e4m3fn.safetensors`, weight dtype `default` | `models/diffusion_models` | [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_2512_fp8_e4m3fn.safetensors) |
| CLIP | `qwen_2.5_vl_7b_fp8_scaled.safetensors`, type `qwen_image`, device `default` | `models/text_encoders` | [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors) |
| VAE | `qwen_image_vae.safetensors` | `models/vae` | [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors) |
| Lightning LoRA | `Qwen\Qwen-Image-Lightning-4steps-V1.0.safetensors`, strength **1** | `models/loras/Qwen/` | [lightx2v/Qwen-Image-Lightning](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Lightning-4steps-V1.0.safetensors). The backslash is the `Qwen` subfolder. |
| Upscale | `4x-ClearRealityV1.pth` | `models/upscale_models` | [Lachter0808/4x-ClearRealityV1](https://huggingface.co/Lachter0808/4x-ClearRealityV1/blob/main/4x-ClearRealityV1.pth) |
| Qwen3-VL-4B-Instruct | chosen inside `AILab_QwenVL` | downloaded by ComfyUI-QwenVL | [Qwen/Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |
| Ollama vision | `qwen3-vl:4b` | Ollama’s own model store | `ollama pull qwen3-vl:4b` |

The Power Lora Loader has a header and no LoRA rows. The Lightning file is the separate `LoraLoaderModelOnly`, and it stays in the chain for every pipeline.

## Custom nodes

| Pack | Nodes in this file | Version string stored on the nodes |
| --- | --- | --- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Fast Groups Muter, Any Switch, Image Comparer, Seed, Power Lora Loader | `42e73c3c48e8268129a6a1ea6d9766913bfc5435`, `8ff50e4521881eca1fe26aec9615fc9362474931`, `1.0.2512112053` |
| [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Set/Get, `ImageResizeKJv2`, `ColorMatch`, `WanVideoNAG` | WanVideoNAG `f7eb33abc80a2aded1b46dff0dd14d07856a7d50` with `aux_id` `kijai/ComfyUI-KJNodes`. Resize `06a60ac3fec854909f35aba20aa5be39ff59a6e3` and ColorMatch `422e10c846768faf26197e8d2b44ceddec736df2` store `aux_id` `aining2022/ComfyUI_Swwan` |
| [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) | Anything Everywhere | `f72d23a7060db657a2775c4dd1f1a85a3efcf5a8`, `25d64ca736648d02c7beca71e242c188361ec5e8` |
| [ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL) | `AILab_QwenVL` | `4af890e8ef5bcf4e27a609e213e742ddde73f4e2` |
| [comfyui-ollama](https://github.com/stavsap/comfyui-ollama) | `OllamaConnectivityV2`, `OllamaOptionsV2`, `OllamaGenerateV2` | `b916c54577cf45c8a259d1ecb5c85c64d07a4e81`, `6db7560576e5a59488708e6be13e07b5aba2432a`, `1f5b5bf54551bc9f0b1a4d2915ad496f6dfd8c36` |
| [ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) | `CR Text`, `CR Text Concatenate` | `d78b780ae43fcf8c6b7c6505e6ffb4584281ceca` |
| [comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) | `FloatSlider` | `b2bb1876def6330fccf1e03cc69d2166cae7bedb` |
| [ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) | `UltimateSDUpscale` | `1.2.2`, `aux_id` `ssitu/ComfyUI_UltimateSDUpscale` |
| [comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) | `🔹Photoshop ComfyUI Plugin` | no `cnr_id` in the file |

The subgraph loaders record `comfy-core` 0.3.48. The subgraph node on the canvas records 0.13.0.

## Tips

- Open `qwen__2512` to see the UNET, CLIP, and VAE loaders. They are inside the subgraph.
- Image-to-image and upscale are titled as Wan 2.2 groups and use WanVideoNAG and Ultimate SD Upscale. The model wired into them is the Qwen-Image stack from `qwen__2512`.
- The denoise slider and the Seed node feed image-to-image and upscale. Text-to-image keeps its own denoise (1) and its own seed widget.
- With the upscale group unmuted, its denoise input follows the slider (saved at 0.577), while the node’s own denoise widget stays 0.07.
- The keyword name and the `key_words ` Get include a trailing space. The concatenate separator is empty, so a keyword and a prompt are joined with nothing between them until you set a separator.
- The Ollama and QwenVL instructions in this file still say they are writing a Flux prompt.
- Load Image points at `6d7d63deda95161d7c4590566e7ee097.jpg`. Pick a file on your machine.
- Setup shared with the other workflows is on the [repo readme](../../README.md).

## Screenshots

| | |
| --- | --- |
| Full graph | ![Full graph](../../docs/images/qwen/overview.png) |
| Manual prompt and Control panel | ![Control panel](../../docs/images/qwen/manual-prompt-and-control.png) |
| Ollama, text-to-image, image-to-image | ![Ollama and pipelines](../../docs/images/qwen/ollama-and-pipelines.png) |
