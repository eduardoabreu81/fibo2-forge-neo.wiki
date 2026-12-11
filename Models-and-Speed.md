# Models and Speed

FIBO 2.0 comes in two models, both about 8 billion parameters:

- **Dev** - the full model: 50 steps, CFG 5. Best for text-to-image when you have the time
- **Edit Turbo** - distilled for editing: 4 steps, CFG 1. It also makes pictures from text alone, in about the time Dev takes for 7 steps

Both use the sampler **Euler** and the schedule type **Simple**. There is no shift to set: it follows the picture's size, as Bria's pipeline does.

![Dev at 30 steps and Edit Turbo at 4 steps, same prompt and seed](images/dev-vs-turbo.jpg)

Same prompt and seed: *A red fox curled asleep in fresh snow at the edge of a pine forest in late afternoon sunlight...* Dev gives the warmer light and the softer depth of field the prompt asks for; Edit Turbo gets the scene right in a fifth of the time, with a flatter light.

## Dev: 30 or 50 steps?

![Dev at 30 and at 50 steps](images/dev-30-vs-50.jpg)

Bria's own pipeline runs Dev at 50 steps, and so does the **FIBO 2.0** preset (**fibo2** on an older Forge Neo). At 30 the picture is already finished and nearly the same - lower the steps when you are trying prompts, and go back to 50 for the one you keep.

## INT8 or GGUF?

![Edit Turbo in INT8 and in GGUF Q4_K_M](images/int8-vs-gguf.jpg)

The GGUF Q4_K_M file of Edit Turbo ([Abiray](https://huggingface.co/Abiray/Fibo-2.0-edit-turbo-GGUF), 5.3 GB) gives nearly the same picture as the INT8 one (8.4 GB) in the same time. Pick GGUF if disk space or memory is short.

The INT8 ConvRot files are the ones the extension is tuned for: on cards that Forge Neo runs in bf16 they use fused kernels (see the README's *Fused Kernels* section). GGUF loads and works, but is not tuned for.

## How long does a picture take?

RTX 2070 (8 GB), Forge Neo in float16. The first picture after switching models also loads the model, so it takes a little longer.

| What | Model | Size | Steps | Time |
| :--- | :--- | :--- | ---: | ---: |
| Text to image | Dev INT8 | 1024x1024 | 50 | 304 s |
| Text to image | Dev INT8 | 1024x1024 | 30 | 176-188 s |
| Text to image | Edit Turbo INT8 | 1024x1024 | 4 | 39 s |
| Text to image | Edit Turbo INT8 | 1424x800 | 4 | 41 s |
| Text to image | Edit Turbo GGUF Q4_K_M | 1424x800 | 4 | 41 s |
| Text to image | Dev INT8 + turbo LoRA | 1024x1024 | 4 | 38-44 s |
| Text to image | Dev GGUF Q4_K_M + turbo LoRA | 1024x1024 | 4 | 42 s |
| Edit, one picture | Edit Turbo INT8 | 1024x1024 | 4 | 38-40 s |
| Edit, painted area (Inpaint) | Edit Turbo INT8 | 1024x1024 | 4 | 50 s |
| Edit, two pictures (ImageStitch) | Edit Turbo INT8 | 1024x1024 | 4 | 577 s |
| Portrait made 16:9 | Edit Turbo INT8 | 1424x800 | 4 | 43-60 s |

An edit with two pictures is slow on an 8 GB card: each picture is given to the model at about 1 megapixel, as upstream does, and the extra one does not fit in its memory.

## Sizes

FIBO 2.0 was trained at about 1 megapixel: 1024x1024, 1424x800, 800x1424, 1216x896... Use sides that are a multiple of 16. Bigger pictures work, and from v0.3.0 the extension keeps their framing - see the README's *Large Pictures* section.
