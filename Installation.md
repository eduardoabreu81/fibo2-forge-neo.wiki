# Installation

1. Open Forge Neo and go to **Extensions** → **Install from URL**
2. Paste `https://github.com/eduardoabreu81/fibo2-forge-neo`, click **Install** and restart the WebUI
3. Download the files from [Comfy-Org/Fibo-2.0](https://huggingface.co/Comfy-Org/Fibo-2.0) and put them in the usual folders:

| Part | File | Folder |
| :--- | :--- | :--- |
| FIBO 2.0 checkpoint | `fibo2_dev_int8_convrot` and/or `fibo2_edit_turbo_int8_convrot` | `models/Stable-diffusion` |
| Qwen3-VL 4B text encoder | `qwen3vl_4b_int8_convrot` | `models/text_encoder` |
| FLUX.2 autoencoder | `flux2-vae` | `models/VAE` |

4. Restart Forge Neo again, so the new text encoder shows up in the list
5. Pick the **FIBO 2.0** UI preset (**fibo2** on an older Forge Neo), the checkpoint, and the text encoder and autoencoder under **VAE / Text Encoder**

> [!Tip]
> Already using FLUX.2? `flux2-vae` is the same autoencoder - you have it.

## GGUF instead of INT8

GGUF checkpoints go in the same folder and load the same way. Q4_K_M is about 5-6 GB instead of 8.4 GB:

- [vantagewithai](https://huggingface.co/vantagewithai/Fibo-2.0-Dev-and-Edit-Turbo-ComfyUI-GGUF) - Dev and Edit Turbo
- [Abiray](https://huggingface.co/Abiray/Fibo-2.0-edit-turbo-GGUF) - Edit Turbo

See [Models and Speed](Models-and-Speed) for how they compare.

## W4A8 for 8 GB cards

[eduardoabreu81/fibo-2.0-w4a8](https://huggingface.co/eduardoabreu81/fibo-2.0-w4a8) has W4A8 files of 4.9 GB, in the same folder too: Edit Turbo, and a Dev file not tested yet. They need the extension's v0.3.4 or newer.

On an RTX 2070 (8 GB), with Edit Turbo at 1024x1024 and 4 steps:

| | INT8 ConvRot | W4A8 |
| :--- | ---: | ---: |
| Text to image | 30-35 s | 32 s |
| Edit (one picture) | 32 s | 63 s |

W4A8 runs at full speed on RTX 30 series cards or newer. On older cards, choose INT8 if you edit a lot and have the disk space.

## Updating

**Extensions** → **Check for updates** → **Apply and restart UI**.

If Forge Neo says the extension is up to date right after a network problem (the internet was down while it checked), run **Check for updates** again once the connection is back. If it still says "latest", the extension folder may need a `git fetch`: open a terminal in `extensions/fibo2-forge-neo`, run `git fetch`, and check again.

## Something missing?

The extension checks your Forge Neo at startup. If a file is missing it says which one in the console, with a `[FIBO 2]` prefix, instead of failing with a generic error. On a Forge Neo that is too old it stays off and tells you so - Forge Neo itself keeps working.
