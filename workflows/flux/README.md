# FLUX Ultimate Workflow

One FLUX.1-dev graph for text-to-image, image-to-image, upscale, a HiRes pass, and inpaint. The Control panel switches the pipeline, the picture source, the prompt source, and two Union ControlNet slots. Prompt text can be typed, or written from the picture by Florence-2, by QwenVL inside ComfyUI, or by Ollama.

The file is a ComfyUI frontend workflow (format 0.4): **186 nodes**, **189 links**, **33 groups**. Saved in frontend 1.38.13.

[Load the workflow](FLUX_Ultimate_Workflow_v1_7.json) · [All three workflows](../../README.md)

![Full graph](../../docs/images/flux/overview.png)

## What it does

`FP8_base` loads FLUX.1-dev fp8, DualCLIP (`clip_l` + `t5xxl_fp16`), and the `ae` VAE. An empty Power Lora Loader sits on that pair, then `ModelSamplingFlux` at max shift **1.15**, base shift **0.4**, width **640**, height **1072**. Set nodes publish `MODEL`, `CLIP`, and `VAE`.

Five red groups are the pipelines. Each one is a `SamplerCustomAdvanced` stack (guider, scheduler, sigmas, latent) and a VAE decode. The decode is Set under its own name: `IMAGE_txt2img`, `IMAGE_img2img`, `IMAGE_upscale`, `IMAGE_HiRes`, `IMAGE_Inpaint`. An Any Switch reads those five in that order. Image Comparer image B and Save Image (prefix `ComfyUI`) take the switch. Comparer image A is the resized input, slide mode. ColorMatch (`hm-mvgd-hm`, strength 1) takes the input as the reference and the switch output as the image to match, and that result goes to Preview Image.

A note in `img_to_img` says the reference sampling implementation adjusts shift from the resolution, and that you can bypass `ModelSamplingFlux` (Ctrl-B) if you do not want that.

## Control panel

The Control group is six rgthree **Fast Groups Muter** nodes, one **Fast Groups Bypasser**, the denoise slider, the `key_words` box, and the noise seed. Muters with `toggleRestriction` **always one** keep a single group in that row unmuted.

![Manual prompt and the Control panel](../../docs/images/flux/manual-prompt-and-control.png)

| Title on the node | Node | Match | Groups it hits |
| --- | --- | --- | --- |
| `pipline` | Fast Groups Muter | color red, title filter empty, sort by position, always one | `text_to_img`, `img_to_img`, `Upscale`, `HiRes Fix (Latent upscale)`, `Inpaint` |
| `IMAGE_Sorce` | Fast Groups Muter | pale blue, title contains `img`, always one | `load_img`, `ps_img` |
| `prompt` | Fast Groups Muter | pale blue, title contains `pr`, always one | `Florence2Run_pr`, `QwenVL_pr`, `Manual_pr`, `ollama_pr` |
| `Controlnet_enable` | Fast Groups Muter | green, always one | `base`, `Control_Net_1`, `Control_Net_2` |
| `Controlnet_model_1` | Fast Groups Muter | pale blue, title contains `CN1`, always one | `CannyEdge_CN1`, `LineArt_CN1`, `DepthAnythingV2_CN1`, `DWPose_CN1` |
| `Controlnet_model_2` | Fast Groups Muter | pale blue, title contains `CN2`, always one | `CannyEdge_CN2`, `LineArt_CN2`, `DepthAnythingV2_CN2`, `DWPose_CN2` |
| `Edgast_sempler` | Fast Groups Bypasser | brown, title filter empty, restriction default | `Detail_Deamon`, `Lying Sigma Sampler` |

`IMAGE_Sorce` picks Load Image or the Photoshop node. It sits in `Control` with the other rows.

The denoise control is a mixlab FloatSlider titled `denoise_Img to_img`. Saved value **0.577**, minimum about **0.00068**, maximum **1**, step **0.001**. It is Set as `Denoise`. The image-to-image scheduler and the HiRes scheduler read that name. Text-to-image, upscale, and inpaint keep the denoise number on their own scheduler widgets.

`key_words_(if_you_nee_it)` is a CR Text, Set as `key_words ` (the name includes a trailing space). CR Text Concatenate places that string first and the prompt second. The separator widget is empty. The box is empty in the saved file.

`Noise` is a RandomNoise node (saved seed `620586695808635`, control after generate `randomize`), Set as `NOISE`.

### What the file opens on

- `text_to_img` and `img_to_img` are both unmuted. `Upscale`, `HiRes Fix (Latent upscale)`, and `Inpaint` are muted. The muter is set to always one; the file was saved with two red groups unmuted. The result switch lists text-to-image first, so that decode is the one the comparer and Save Image see while both groups run.
- Image: `load_img` unmuted, `ps_img` muted.
- Prompt: `Manual_pr` unmuted. Florence-2, QwenVL, and Ollama muted.
- Conditioning: green `base` unmuted. `Control_Net_1` and `Control_Net_2` muted.
- Slot 1 preprocessor that is unmuted: `DepthAnythingV2_CN1`. Slot 2’s group is muted.
- `Edgast_sempler`: Detail Daemon and Lying Sigma are both bypassed.

## Groups

| Group | Role | Saved |
| --- | --- | --- |
| `FP8_base` | UNET, DualCLIP, VAE, empty Power Lora Loader, ModelSamplingFlux, Set `MODEL` / `CLIP` / `VAE` | on |
| `Text_encoder` | Gets the four prompt strings, Any Switch, key_words concatenate, CLIP Text Encode, Set `Base_Condition ` | on |
| `input`, `resize`, `load_img`, `ps_img` | Load Image or Photoshop, mask switch, resize, Set `IMAGE` / `WIDTH` / `HEIGHT` / `MASK` / `IMG_Prompt` | Load Image on, Photoshop muted |
| `Manual_pr`, `QwenVL_pr`, `Florence2Run_pr`, `ollama_pr` | Prompt sources | Manual on, the other three muted |
| `conrolnet` plus `CannyEdge_CN1`, `LineArt_CN1`, `DepthAnythingV2_CN1`, `DWPose_CN1` | Union ControlNet slot 1 | Depth Anything V2 preprocessor on; Canny and the Zoe preprocessor muted |
| `Control_Net_2` plus the `CN2` groups | Union ControlNet slot 2, stacked on slot 1 | muted |
| `base`, `Control_Net_1` | Green broadcasters for raw conditioning and for slot 1’s applied conditioning | `base` on, `Control_Net_1` muted |
| `Sampler_Base`, `Detail_Deamon`, `Lying Sigma Sampler` | `dpmpp_2m` through Lying Sigma and Detail Daemon, then Anything Everywhere | both modifier groups bypassed |
| `text_to_img`, `img_to_img`, `Upscale`, `HiRes Fix (Latent upscale)`, `Inpaint` | Pipelines | text and image on, the other three muted |
| `final_image` | Gets the five decodes, Any Switch, ColorMatch | on |
| `Control`, `key_words` | Panel, slider, keywords | on |

`key_words`’s group rectangle contains no nodes. The CR Text widget lives in `Control`.

## Sampling

The sampler that is actually wired is `KSamplerSelect` **`dpmpp_2m`**. It goes into Lying Sigma, then Detail Daemon, then an Anything Everywhere that feeds the sampler input of every `SamplerCustomAdvanced`. Both modifier nodes are bypassed, so `dpmpp_2m` passes through. A second `KSamplerSelect` is set to `euler` and has no outgoing link.

Lying Sigma widgets: **-0.05**, **0.05**, **0.65**. Detail Daemon widgets: **0.5**, **0.2**, **0.8**, **0.5**, **0.5**, **0**, **0**, **0**, smooth **true**, **0**.

| | Text to image | Image to image | Upscale | HiRes Fix | Inpaint |
| --- | --- | --- | --- | --- | --- |
| Saved | unmuted | unmuted | muted | muted | muted |
| Latent | Empty SD3 latent **640×1072**, batch 1 | VAE encode of `IMAGE` | VAE encode of `IMAGE` | Image Scale By **lanczos × 1.25**, then VAE encode | `InpaintModelConditioning`, noise mask **on**, from `IMAGE` and `MASK` |
| Scheduler | `simple`, **20** steps, denoise **1** | `simple`, **20** steps, denoise from the slider | `simple`, **20** steps, denoise **1** | `simple`, **20** steps, widget denoise **0.53**, input linked to `Denoise` | `beta`, **12** steps, denoise **0.5** |
| Flux Guidance | **3.5** | **3.5** | **2**, after ControlNetApplySD3 | **3.5** | **3.5** |
| Noise Get | `NOISE_0` | `NOISE` | `NOISE` | `NOISE_0` | `NOISE` |

Upscale loads `jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors` and applies it with ControlNetApplySD3 at strength **1**, start **0**, end **0.728**. The negative side of that apply is ConditioningZeroOut.

![Image-to-image group](../../docs/images/flux/img-to-img.png)

The image-to-image group in that screenshot is the stack that is live together with text-to-image: Flux Guidance 3.5, Basic Guider, Basic Scheduler (`simple`, 20), SamplerCustomAdvanced, VAE encode and decode.

## Prompt sources

The Text_encoder Any Switch order is Florence-2, QwenVL, manual, Ollama. The first of those that runs supplies the string. The panel is always-one, and the save leaves manual on.

**Manual** (`PrimitiveStringMultiline`), Set as `PR_Manual`:

> beautiful photography of a gorgeous-haired artist, she is natural, having her hair in a casual bun, looking happily into camera, cinematic

**QwenVL** (`AILab_QwenVL`, pack ComfyUI-QwenVL). Model `Qwen3-VL-4B-Instruct`, quantization `8-bit (Balanced)`, attention `auto`, preset `🖼️ Simple Description`, `max_tokens` **64**, keep model loaded **off**, seed fixed. The system text asks for one English prompt for Flux, covering subject, environment, lighting, camera, and style, under **250** words. The image is `IMG_Prompt` resized to width **512**, height **0**, nearest-exact, method `resize`, divisible by **15**. The caption is Set as `PR_QwenVl`.

**Florence-2.** Loader: `Florence-2-large`, precision `fp16`, attention `sdpa`. Run task `detailed_caption`. The caption is Set as `PR_Florance2` (spelled that way on the Set node).

**Ollama.** `OllamaConnectivityV2` at `http://127.0.0.1:11434`, model `qwen3-vl:4b`, keep-alive **0** minutes. `OllamaGenerateV2` uses a system text that asks for one English Flux prompt under **100** words, and the user text `Describe the image in detail.` The caption is Set as `PR_ollama`. `OllamaOptionsV2` sits in the group. Its output has no link to `OllamaGenerateV2`.

`IMG_Prompt` is the Load Image output through `ImageCropByMask`. That crop node is bypassed, so the image passes through.

## ControlNet

Both slots load `Flux-dev-ControlNet-Union-Pro-2.0.safetensors` and set the union type to `auto`. Pixel Perfect Resolution is **416×512**, resize mode **Just Resize**. Preprocessors are saved at resolution **512**. Apply ControlNet on each slot is strength **0.70**, start **0**, end **0.70**. Both negative encodes are empty.

Slot 1 (`conrolnet`, spelled that way on the group) applies ControlNet to the CLIP encode. The apply output feeds the Anything Everywhere inside the green `Control_Net_1` group. That broadcaster is muted in the save. The green `base` group broadcasts the raw CLIP encode, and the stored wireless links carry that conditioning into each pipeline’s condition switch.

Slot 2’s Apply takes slot 1’s positive as its positive input, so slot 2 is stacked on slot 1. Its Anything Everywhere is inside the muted `Control_Net_2` group.

Preprocessor groups and the nodes inside them:

| Group | Node in the file | Saved |
| --- | --- | --- |
| `CannyEdge_CN1` | `CannyEdgePreprocessor` | muted |
| `LineArt_CN1` | group rectangle is empty. The `LineArtPreprocessor` sits in the parent `conrolnet` group | muted |
| `DepthAnythingV2_CN1` | `DepthAnythingV2Preprocessor` | unmuted |
| `DWPose_CN1` | `Zoe_DepthAnythingPreprocessor` | muted |
| `CannyEdge_CN2` | `CannyEdgePreprocessor` | muted with slot 2 |
| `LineArt_CN2` | group rectangle is empty. The `LineArtPreprocessor` sits in `Control_Net_2` | muted |
| `DepthAnythingV2_CN2` | `DepthAnythingV2Preprocessor` | muted |
| `DWPose_CN2` | `DWPreprocessor` | muted |

The green muter matches green groups. `conrolnet` is pale blue, so its loader, union type, and the unmuted preprocessor keep running while `base` is the green selection. The green row selects which conditioning broadcaster is unmuted.

## Models

Filenames are the loader widgets. A backslash in a widget is a subfolder from a Windows save; this file’s ControlNet names have no subfolder.

| Role | Filename the loader expects | Folder | Download |
| --- | --- | --- | --- |
| UNET | `flux1-dev-fp8.safetensors`, weight dtype `default` | `models/diffusion_models` | [Kijai/flux-fp8](https://huggingface.co/Kijai/flux-fp8/blob/main/flux1-dev-fp8.safetensors) |
| CLIP-L | `clip_l.safetensors` | `models/text_encoders` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors) |
| T5-XXL fp16 | `t5xxl_fp16.safetensors`, DualCLIP type `flux`, device `default` | `models/text_encoders` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) |
| VAE | `ae.safetensors` | `models/vae` | [black-forest-labs/FLUX.1-dev `ae.safetensors`](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/ae.safetensors). Same filename: [ffxvs/vae-flux](https://huggingface.co/ffxvs/vae-flux/blob/main/ae.safetensors) |
| ControlNet, both slots | `Flux-dev-ControlNet-Union-Pro-2.0.safetensors` | `models/controlnet` | [Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0](https://huggingface.co/Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0/blob/main/diffusion_pytorch_model.safetensors). Rename `diffusion_pytorch_model.safetensors` to the loader name. One copy serves both loaders. |
| Upscale ControlNet | `jasperaiFlux.1-dev-Controlnet-Upscaler.safetensors` | `models/controlnet` | [jasperai/Flux.1-dev-Controlnet-Upscaler](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler/blob/main/diffusion_pytorch_model.safetensors). Rename `diffusion_pytorch_model.safetensors` to the loader name. |
| Qwen3-VL-4B-Instruct | chosen inside `AILab_QwenVL` | downloaded by ComfyUI-QwenVL | [Qwen/Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) |
| Florence-2-large | `Florence-2-large` in the loader | downloaded by ComfyUI-Florence2 | [microsoft/Florence-2-large](https://huggingface.co/microsoft/Florence-2-large) |
| Ollama vision | `qwen3-vl:4b` | Ollama’s own model store | `ollama pull qwen3-vl:4b` |

Canny, LineArt, Depth Anything V2, Zoe, and DWPose weights are downloaded by comfyui_controlnet_aux the first time that preprocessor runs.

The Power Lora Loader has a header and no LoRA rows.

The main resize, after the image switch, is **1024×1024**, bilinear, method **stretch**, divisible by **1**, device `cpu`. Width, height, image, and mask are then Set for the rest of the graph.

## Custom nodes

| Pack | Nodes in this file | Version string stored on the nodes |
| --- | --- | --- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Power Lora Loader, Fast Groups Muter, Fast Groups Bypasser, Any Switch, Image Comparer, Mute / Bypass Repeater, Mute / Bypass Relay | `42e73c3c48e8268129a6a1ea6d9766913bfc5435`, `1.0.2512112053` |
| [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Set/Get, `ImageResizeKJv2`, `ImageCropByMask`, `ColorMatch` | `06a60ac3fec854909f35aba20aa5be39ff59a6e3`, `422e10c846768faf26197e8d2b44ceddec736df2`. Those three image nodes also store `aux_id` `aining2022/ComfyUI_Swwan` |
| [cg-use-everywhere](https://github.com/chrisgoringe/cg-use-everywhere) | Anything Everywhere | `7.5.2` |
| [ComfyUI-QwenVL](https://github.com/1038lab/ComfyUI-QwenVL) | `AILab_QwenVL` | `4af890e8ef5bcf4e27a609e213e742ddde73f4e2` |
| [ComfyUI-Florence2](https://github.com/kijai/ComfyUI-Florence2) | `Florence2ModelLoader`, `Florence2Run` | `18f62acf57b02f4e94282dcb74ee8f6dd7ca8878` |
| [ComfyUI-Detail-Daemon](https://github.com/Jonseed/ComfyUI-Detail-Daemon) | `DetailDaemonSamplerNode`, `LyingSigmaSampler` | `1.1.3`, `f391accbda2d309cdcbec65cb9fcc80a41197b20` |
| [comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) | `FloatSlider` | `b2bb1876def6330fccf1e03cc69d2166cae7bedb` |
| [comfyui-ollama](https://github.com/stavsap/comfyui-ollama) | `OllamaConnectivityV2`, `OllamaOptionsV2`, `OllamaGenerateV2` | `b916c54577cf45c8a259d1ecb5c85c64d07a4e81`, `6db7560576e5a59488708e6be13e07b5aba2432a`, `1f5b5bf54551bc9f0b1a4d2915ad496f6dfd8c36` |
| [ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) | `CR Text`, `CR Text Concatenate` | `d78b780ae43fcf8c6b7c6505e6ffb4584281ceca` |
| [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) | `AIO_Preprocessor`, `PixelPerfectResolution` | `83463c2e4b04e729268e57f638b4212e0da4badc`, `1.1.0` |
| [comfyui-photoshop](https://github.com/NimaNzrii/comfyui-photoshop) | `🔹Photoshop ComfyUI Plugin` | no `cnr_id` in the file |

Core nodes in the file record `comfy-core` versions from 0.3.30 through 0.13.0 depending on the node (`UNETLoader` and `DualCLIPLoader` record 0.3.34).

## Tips

- Text-to-image and HiRes Fix read a Get named `NOISE_0`. The Control panel Sets `NOISE`. Image-to-image, upscale, and inpaint read `NOISE`. KJNodes matches the name string, including the trailing space on `key_words ` and `Base_Condition `.
- The result Any Switch order is text-to-image, image-to-image, upscale, HiRes, inpaint. With two pipelines unmuted, the earlier one is what Save Image and the comparer show.
- `DWPose_CN1` contains a Zoe Depth Anything preprocessor. `DWPreprocessor` is the node in `DWPose_CN2`. The LineArt group rectangles are empty; the LineArt nodes sit in the parent groups.
- QwenVL’s instruction says under 250 words and `max_tokens` is 64. Ollama’s instruction says under 100 words.
- Load Image points at `1d3827825ba942e0dcf63f15ec1c467e.jpg`. Pick a file on your machine.
- Setup shared with the other workflows (Ollama, Photoshop panel, install order) is on the [repo readme](../../README.md).

## Screenshots

| | |
| --- | --- |
| Full graph | ![Full graph](../../docs/images/flux/overview.png) |
| Manual prompt and Control panel | ![Control panel](../../docs/images/flux/manual-prompt-and-control.png) |
| Image-to-image | ![Image-to-image](../../docs/images/flux/img-to-img.png) |
