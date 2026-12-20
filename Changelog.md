# Changelog

See also the [releases](https://github.com/eduardoabreu81/fibo2-forge-neo/releases).

## v0.6.3 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.6.2 - Edits With Any Seed

- **Edits with the seed that made the picture come out right** - editing a picture with the seed and size that made it gave a harsher picture, and left an edit of the whole scene half done: asked for night, the sky went dark and the city below stayed in daylight. Any seed works now, on Forge Neo and on reForge. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same, pixel for pixel
- **Day to night works** - the README and this wiki used to say that Edit Turbo barely changes the light of a whole scene. The test behind that line had made the picture and the edit with the same seed

## v0.6.1 - Right Shift At Every Size On Current Forge Neo

- **Every picture size gets its own settings again** - since its December 13 update, Forge Neo no longer tells the extension how large the picture is, so every size was generated with the shift and RoPE scale of 1024x1024, Hires fix included. Fixed, also for the extra passes that Visage's refine and ADetailer run; older Forge Neo versions keep working ([#7](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/7), thanks to [@aoleg](https://github.com/aoleg))
- **Reload UI keeps FIBO 2 on** - after Reload UI the extension took its own model for Forge Neo's native support and turned itself off ([#7](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/7), thanks to [@aoleg](https://github.com/aoleg))
- **Edit Turbo in large pictures** - the README now recommends 8 steps or more above 1 MP: in a 2048x1536 test, 4 steps left plastic-looking skin and a fine weave over the picture

## v0.6.0 - Masked Edits And New Shapes On reForge

- **Masked edits on reForge** - in img2img Inpaint, paint the area, write the change and set Denoising strength to 1: the img2img picture is the one edited, with the painted area greyed out for the model, as on Forge Neo
- **New shapes on reForge** - in txt2img, a reference picture with other proportions than the size sliders is fitted inside and the model draws the sides; in img2img, **Resize and fill** gets its sides redrawn instead of stretched
- **Text pictures from the middle of the generation, on reForge** - as on Forge Neo, drawn with Bria's fonts, so accented words such as CAFÉ COM LEITE come out right
- **No "not verified" notice on reForge** - reForge lists the extension among its verified third-party scripts, so the "is not verified with third-party scripts" notice it writes on every generation of other families no longer names it
- **Forge Neo unchanged** - the same pictures as v0.5.0, pixel for pixel

## v0.5.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6), which loads FIBO 2 on ComfyUI's code; structured captions, the null caption and text rendering already work there, and the extension adds what reForge lacks without changing any reForge file
- **Editing on reForge** - reForge's own **Reference images** field (up to three), sized as upstream sizes them, inside the edit JSON
- **JSON captions survive sd-dynamic-prompts** on reForge
- **Not on reForge yet** - masked edits, changing the shape, and the text pictures only from the middle of the generation
- **Forge Neo unchanged** - everything works as in v0.4.0

## v0.4.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **FIBO 2.0** and shows in Forge's **Preset Editor** (Settings > System), where you can change it, as the **FIBO2** page of Settings did
- **Dev and Edit Turbo suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Dev** profile (Euler, Simple, 50 steps, CFG 5) and an **Edit Turbo** profile (Euler, Simple, 4 steps, CFG 1) are suggested

## v0.3.4 - Faster Edits on 8 GB Cards

- **Edits no longer spill out of the GPU** - Forge now keeps enough memory free for an edit, counting the picture being edited as ComfyUI does. With a small quantized checkpoint on an 8 GB card the edit used to overflow into system memory: on an RTX 2070, a 1024x1024 edit with the W4A8 Edit Turbo went from 3-4 minutes to about 1 minute. Pictures come out the same, and INT8 edits and text-to-image keep their speed

## v0.3.3 - Diffusers LoRAs

- **LoRAs from diffusers / PEFT trainers** - LoRAs that train the attention layers under their diffusers names (`to_q`, `to_k`, `to_v`, `to_out.0`) now load instead of being skipped with "LoRA mismatch" - for example [ForceEdit](https://huggingface.co/ming0531/ForceEdit) for Edit Turbo - see [LoRAs](LoRAs) ([#6](https://github.com/eduardoabreu81/fibo2-forge-neo/issues/6), thanks to [@Marek778-ops](https://github.com/Marek778-ops) for the report)

## v0.3.0 - Large Pictures

- **[FIBO 2] RoPE scale** - ComfyUI's ScaleROPE for pictures well above 1 MP, which otherwise turn into a wider scene with smaller subjects (thanks to [@aoleg](https://github.com/aoleg))
- **Auto, on by default** - pictures above 1 MP keep the framing of 1 MP, set from each pass's size, Hires fix included; turn it off to use the slider (0.7 to 1)
- **Settings moved** - every FIBO 2 setting is now under **Settings → Extensions → FIBO 2**; saved values carry over

This version brings together the three steps of [PR #5](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/5), whose commits are labeled 0.3.0, 0.3.1 and 0.3.2.

## v0.2.0 - Fused Kernels

- **Faster steps** - the model runs on comfy-kitchen's fused kernels, as ComfyUI does for FIBO 2.0 (thanks to [@aoleg](https://github.com/aoleg), [PR #2](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/2))
- **[FIBO 2] Fused kernels** setting - off runs the previous path, for comparisons
- **A new shape for a picture** - a portrait made landscape, with the model drawing the sides - see [Changing the Shape](Changing-the-Shape) ([#1](https://github.com/eduardoabreu81/fibo2-forge-neo/issues/1))
- **Edits repeat** - the same edit with the same seed now gives the same picture every time ([PR #4](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/4))
- **A single ImageStitch picture sets the size** - about 1 megapixel in its proportions, so faces no longer change with the sliders' size ([#1](https://github.com/eduardoabreu81/fibo2-forge-neo/issues/1), [PR #3](https://github.com/eduardoabreu81/fibo2-forge-neo/pull/3))

## v0.1.0 - First Release

- **FIBO 2.0 in Forge Neo** - Bria's Dev and Edit Turbo models, with their Qwen3-VL 4B text encoder, in INT8 or GGUF
- **Structured captions** - Bria's JSON captions (VGL), cleaned as in training, or plain text - see [Text to Image](Text-to-Image)
- **Text that renders** - each `text_render` entry is shown to the text encoder as a picture of its words, accents included - see [Text Rendering](Text-Rendering)
- **Editing in img2img** - Edit Turbo changes the img2img picture following your instruction; ImageStitch adds more pictures, Inpaint limits the change to a painted area - see [Editing](Editing)
- **Upstream's schedule** - the shift follows the picture's size, as Bria's pipeline sets it
- **fibo2** UI preset - Dev's settings, ready to generate
