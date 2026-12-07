# MiniMax H3 RefPack → Long Video (OBVPM Timeline)

A ComfyUI workflow for making **long Ref2V videos with MiniMax H3**:

1. **Create RefPacks** from images, video or audio (characters, props, locations, voices).
2. **Combine RefPacks** as references for each shot.
3. **Generate shots one by one** (Ref2V with audio) and **build the long video on the OBVPM timeline**, extending or replacing clips as you go.

The model setup can be swapped from inside the workflow:

| Option | Choices |
|---|---|
| Diffusion model | **H3 Base Ref2VA** · **Fast H3 Omni** |
| Acceleration | **Pi-H3 4-step** · **Pi-H3 2-step** · none (full scheduler) |
| Text encoder | **Qwen3-VL 32B int8** (standard) · **Qwen 3.5 9B** or **Qwen 3.5 2B** with a **Plato's Key** adapter (much lighter) |

**Video walkthroughs and docs**
- Creating and connecting RefPacks: [YouTube tutorial](https://www.youtube.com/watch?v=k2bDxBMYdZ8)
- Using the OBVPM Timeline: [comfyui-obvpm-timeline README](https://github.com/chanon/comfyui-obvpm-timeline)

---

## Files

| File | What it is |
|---|---|
| [`video_refpack_pi_h3_obvpm_timeline.json`](video_refpack_pi_h3_obvpm_timeline.json) | The workflow. Drag it into ComfyUI. |
| [`LICENSE`](LICENSE) | MIT |
| `docs/screenshots/` | Screenshots used in this README |
| `examples/reference_images/` | Sample reference images for building RefPacks |

---

## Requirements

- **A recent ComfyUI build with native MiniMax H3 support.** The workflow uses core nodes such as `MiniMaxH3SigmaShift`, `BlockSparseAttention`, `ModelAttentionBackend`, `ResolutionSelector` and `ManualSigmas`. If any of them show up red, update ComfyUI.
- ComfyUI frontend **1.61+** (the workflow was saved with 1.61.15).
- Tested on: **RTX 4060 Ti 16 GB**, Ryzen 7 5700X, **48 GB system RAM**.
  - Standard text encoder (Qwen3-VL 32B): segments of up to **~10 s at ~1 MP** each.
  - Qwen 3.5 9B + Plato's Key: **11–12 s segments at ~1 MP** with no memory trouble.

  The diffusion models and the 32B text encoder are 20–27 GB files, so a lot of system RAM (or a fast page file) helps with offloading.

### Custom nodes

Install them with ComfyUI-Manager ("Install Missing Custom Nodes") or `comfy node install <id>`.

| Node pack | Registry ID | Used for |
|---|---|---|
| [BExplains MiniMax H3 RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks) | `bexplains-h3-refpacks` | Encoding images, video and audio into RefPacks; H3 RefPack conditioning |
| [BExplains RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) | `bexplains-refpacks` | Required by the pack above: save, load, add and inspect RefPacks |
| [OBVPM](https://github.com/chanon/comfyui-obvpm) | `comfyui-obvpm` | `Bundle` / `Unbundle` (shared resolution values) |
| [OBVPM Timeline](https://github.com/chanon/comfyui-obvpm-timeline) | `comfyui-obvpm-timeline` | `H3Timeline`, `H3MCtxApplyPins`, `H3TrimAndSaveVideoWithMCtx`, `H3ResultPreview`, `H3VramHeadroom`, `H3LivePreview` |
| [H3 Text Encoders (Plato's Key)](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) | `comfyui-h3-text-encoders` | `PlatosKeyPatchCLIP` for the small Qwen 3.5 encoders |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | `rgthree-comfy` | Fast Groups Muter, Any Switch, Power Lora Loader |
| [KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | `comfyui-kjnodes` | Set / Get nodes |
| [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) | `comfyui-impact-pack` | `Select Nth Item` (picks the prompt for the current shot) |
| [Mixlab Nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) | `comfyui-mixlab-nodes` | `Text Split By Delimiter` (splits the multi-shot prompt) |

Versions this was tested with: bexplains-h3-refpacks 1.1.3, comfyui-obvpm 0.2.16, comfyui-obvpm-timeline 0.1.4, comfyui-h3-text-encoders 0.6.0, rgthree-comfy 1.0.2610050029, comfyui-kjnodes 1.5.2, comfyui-impact-pack 8.28.3, comfyui-mixlab-nodes 0.46.0.

---

## Models

You only need the models for the options you plan to use. **Required** items are needed in every setup.

### Diffusion models → `models/diffusion_models/`

| File | Option | Download |
|---|---|---|
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | Diffusion Model 01: H3 Base | [Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot](https://huggingface.co/Abiray/Minimax-H3-nvfp4-INT4-INT8-Convrot/tree/main) |
| `fasth3_omniref_8step_pruned_int8_convrot.safetensors` | Diffusion Model 02: Fast H3 Omni (8-step) | [FastVideo/FastH3-Omni-Comfy](https://huggingface.co/FastVideo/FastH3-Omni-Comfy/tree/main/diffusion_models) |

### Acceleration LoRAs → `models/loras/`

| File | Option | Download |
|---|---|---|
| `minimax_pi_h3_1_5_4step_fl2va_pruned_rank_64_fp16.safetensors` | Acceleration 01: Pi-H3 4-step | [Kijai/MiniMax-H3_comfy](https://huggingface.co/Kijai/MiniMax-H3_comfy/tree/main/loras/pi-H3) |
| `minimax_pi_h3_1_5_2step_fl2va_pruned_rank_64_fp16.safetensors` | Acceleration 02: Pi-H3 2-step | [Kijai/MiniMax-H3_comfy](https://huggingface.co/Kijai/MiniMax-H3_comfy/tree/main/loras/pi-H3) |

Pi-H3 by Hansheng Chen: [model](https://huggingface.co/Lakonik/pi-H3) · [blog](https://hanshengchen.com/blog/pi-h3/) · [paper](https://arxiv.org/abs/2611.22287) · [code](https://github.com/Lakonik/LakonLab). The files above are Kijai's ComfyUI conversions. Use them with `euler`, CFG 1 and the `ManualSigmas` already set in each acceleration group.

### Text encoders → `models/text_encoders/`

| File | Option | Download |
|---|---|---|
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | CLIP 01: Qwen3-VL 32B int8 (standard) | [Comfy Hub](https://comfy.org/hub/models/local/qwen3vl-32b-minimax-h3-int8-convrot/) |
| `qwen3.5_9b_w4a8_gptq.safetensors` | CLIP 02: Qwen 3.5 9B | [Comfy Hub](https://comfy.org/hub/models/local/qwen3-5-9b-w4a8-gptq/) |
| `qwen3.5_2b_bf16.safetensors` | CLIP 03: Qwen 3.5 2B | [Comfy-Org/Qwen3.5](https://huggingface.co/Comfy-Org/Qwen3.5/tree/main/text_encoders) |

### Plato's Key adapters → `models/clip_projections/`

Only needed for the Qwen 3.5 options.

| File | Option | Download |
|---|---|---|
| `minimax_h3_32b_pk_ridge_qwen3.5_9b.safetensors` | CLIP 02: Qwen 3.5 9B | [download](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/qwen3.5/minimax_h3_32b_pk_ridge_qwen3.5_9b.safetensors) |
| `minimax_h3_32b_pk_ridge_qwen3.5_2b.safetensors` | CLIP 03: Qwen 3.5 2B | [download](https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3/resolve/main/qwen3.5/minimax_h3_32b_pk_ridge_qwen3.5_2b.safetensors) |

The [ComfyUI-H3-Text-Encoders README](https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders) also lists `pk_lora` adapters, which you can use instead.

### VAEs (required) → `models/vae/`

| File | Download |
|---|---|
| `minimax_h3_video_vae_fp16.safetensors` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) · [Comfy Hub](https://comfy.org/hub/models/local/minimax-h3-video-vae-fp16/) |
| `minimax_h3_audio_vae_fp32.safetensors` | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) |

### Live preview (optional) → `models/vae_approx/`

| File | Download |
|---|---|
| `taeh3.safetensors` | [Kijai/MiniMax-H3-TAE](https://huggingface.co/Kijai/MiniMax-H3-TAE) |

### RefPacks → `models/refpacks/`

RefPacks you create are saved here, and the `Load RefPack` nodes read from here. The workflow references the author's own packs (`logo_hatched_egg_vert`, `phoenix_egg_intact`, `pico_assistance_bot`). **They are not included because of their size.** Build your own from images, video or audio in [step 1](#1-create-refpacks), using the sample images in [`examples/reference_images/`](examples/reference_images/) if you like, then select them in the `Load RefPack` nodes.

---

## Workflow layout

![Workflow options](docs/screenshots/workflow_options.png)

Use the **Fast Groups Muter** nodes at the top to turn sections on and off. Each muter controls every group whose title starts with its name, and each group has its own yes/no toggle:

| Muter | Controls groups |
|---|---|
| **Create Refpack** | `Create Refpack - Image / Video / Audio` |
| **CLIP Options** | `CLIP Options 01–03` (enable **one**) |
| **Diffusion Model Chooser** | `Diffusion Model 01–02` (enable **one**) |
| **Acceleration Option** | `Acceleration Option 01–02` (enable **one**, or none) |

The `Any Switch` nodes (CLIP, diffusion model, sigmas) pass along whichever option is enabled, so you only change the muters and never have to rewire.

---

## How to use

### 1. Create RefPacks

![Create RefPack groups](docs/screenshots/create_refpacks.png)

1. In the **Create Refpack** muter, set the group you need (`Image`, `Video` or `Audio`) to **yes**.
2. Load your source:
   - **Image:** a character sheet, prop or location image in `Load Image`.
   - **Video:** a clip for motion or performance reference. Set the fps and trim.
   - **Audio:** a voice or sound reference.
3. Set **Refpack Name** (e.g. `astronaut`). The same text names the reference inside the pack and the file saved to `models/refpacks/`.
4. Queue. Repeat for every character, prop and location.
5. Set the Create Refpack groups back to **no** before generating video.

For a full walkthrough of creating RefPacks, watch the [YouTube tutorial](https://www.youtube.com/watch?v=k2bDxBMYdZ8).

Sample input images are in [`examples/reference_images/`](examples/reference_images/):

| Image | Use it as |
|---|---|
| <img src="examples/reference_images/astronaut.jpg" width="320" alt="astronaut"><br>`astronaut.jpg` | Character sheet: the astronaut |
| <img src="examples/reference_images/curved_hallway.png" width="140" alt="curved hallway"><br>`curved_hallway.png` | Location: the curved sci-fi hallway |

The prompt saved in the workflow uses these two: the astronaut is `<Picture 1>` (`<Subject 1>`) and the hallway is `<Picture 2>` (`<Subject 2>`). Add them to the references in that order, and check the numbering in `Inspect RefPacks`.

### 2. Set up references

![H3 References group](docs/screenshots/connect_references.png)

In the **H3 References** group:

- Use `Load RefPack` to load saved packs, or `H3 Encode Images` + `Load Image` to add a one-off image reference without saving it.
- Chain them with `Add RefPack`. The **role** (`subject` or `reference`) decides how H3 uses each one.
- `Inspect RefPacks` shows the tag mapping (`<Subject 1>`, `<Picture 1>` …) and the compiled prompt, so you can check which tag means what before writing the prompt.
- Bypass (Ctrl+B) any reference you don't need for the current shot.

The [YouTube tutorial](https://www.youtube.com/watch?v=k2bDxBMYdZ8) also covers connecting RefPacks and the subject/reference roles.

### 3. Model, settings and prompts

![H3 Inputs group](docs/screenshots/prompt_and_resolution.png)

1. Choose the **diffusion model**, **acceleration** and **text encoder** with the muters (see [Workflow layout](#workflow-layout)).
2. In **H3 Inputs**:
   - **Resolution Selector:** aspect ratio and size.
   - **Set Base Folder:** the project folder name. Clips are saved under `output/<base folder>/`.
   - **H3 Prompt:** write one prompt per shot in the H3 rewrite format (`subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`). **Separate shots with a line containing `=====`.**
   - **Select Nth Item:** the index of the shot to generate (0 = first prompt).
3. The **Model Optimization** group (sigma shift, attention backend, block-sparse attention, VRAM headroom, live preview) works with its default settings.

### 4. Build the long video on the OBVPM timeline

![OBVPM Timeline group](docs/screenshots/obvpm_timeline_nodes.png)

1. Set **duration_seconds** on `H3 MCtx Timeline` and queue a shot. `H3 MCtx Trim and Save Video` saves it as `output/<base folder>/clip_XXXXX.mp4`, and it appears on the timeline.
2. Arrange the clips on the timeline. Use **cut left**, **split** and **cut right** to trim them.
3. Choose what the next run does: **extend clip** continues from the end of the selected clip (the bar under the timeline shows e.g. `next run extends clip_00005.mp4`), and **prepend clip** generates a shot that leads into it. Otherwise the next run makes a new clip.
4. Change the shot index, update the references, queue again, and repeat until the timeline is complete.
5. Preview with **quick** or **full**, then **export** (or **upscale**) the final video. `H3 MCtx Result Preview` shows the result of the last run.

See the [comfyui-obvpm-timeline README](https://github.com/chanon/comfyui-obvpm-timeline) for all the timeline controls.

---

## Tips

**Text encoder**
- **Qwen 3.5 9B** is my default.
- Switch to **Qwen 3.5 2B** when you need more free memory.
- If generations keep hallucinating over several tries, use **Qwen3-VL 32B**, and lower the resolution or duration to make room for it.

**Model and acceleration**
- Drafts: **Pi-H3 2-step**.
- Production: **Pi-H3 4-step**.
- If you get extra limbs or glitches, try **Fast H3 Omni (8 steps)** or **H3 Base (20 steps)** with acceleration off.

**Timeline**
- With **extend clip** or **prepend clip**, the OBVPM Timeline takes **39 frames (1.625 s)** of overlap from the clip you extend or prepend by default. Add about **2 seconds** to your target duration to make up for it.
- Use **extend** only when the next shot continues the previous one as one continuous shot. For a new shot (a cut), generate a new clip.
- On a 16 GB card (RTX 4060 Ti), **10–12 s segments at ~1 MP** with the 9B text encoder run without problems.

**Prompts**
- I write full structured prompts in the H3 format (`subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, …).
- For a short plain prompt instead, let the RefPack **prompt compilation** expand it: turn **Allow Raw Prompt** off in `BExplains H3 RefPack Conditioning`, and turn it off in `Inspect RefPacks` too so the preview matches.

## Credits

- Workflow by **Emil Chandrawisesa** ([@chandrawisesa](https://github.com/chandrawisesa))
- MiniMax H3 / Hailuo by MiniMax
- RefPacks nodes by **BExplains**
- OBVPM and OBVPM Timeline by **chanon**
- Plato's Key text encoder adapters by **alisson-anjos (Alissonerdx)**
- Pi-H3 by **Hansheng Chen (Lakonik)**, ComfyUI conversions and TAEH3 by **Kijai**
- Fast H3 Omni by **FastVideo**, H3 int8 convrot quant by **Abiray**, text encoders and VAEs from **Comfy-Org**
- rgthree, kijai (KJNodes), ltdrdata (Impact Pack), shadowcz007 (Mixlab)

## License

Workflow and sample files: [MIT](LICENSE).

The models are under their own licenses. MiniMax H3 and the Pi-H3 LoRAs are released under the **MiniMax H3 Community License Agreement**.
