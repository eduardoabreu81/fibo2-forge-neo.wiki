# FIBO 2 for Forge Neo

Generate and edit with **[FIBO 2.0](https://huggingface.co/briaai/Fibo-2.0-dev)** by Bria inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo): text-to-image from a structured JSON caption or plain text, and image editing with Edit Turbo in img2img.

This wiki shows the extension at work with real pictures, made while it was built and tested. Each picture says how it was made - model, steps, prompt and time - so you can make it again and know what to expect.

![Dev and Edit Turbo, same prompt and seed](images/dev-vs-turbo.jpg)

## Pages

- **[Installation](Installation)** - the files you need and where they go
- **[Models and Speed](Models-and-Speed)** - Dev, Edit Turbo, INT8 or GGUF, and how long a picture takes
- **[Text to Image](Text-to-Image)** - plain prompts, VGL captions, and putting things where you want them
- **[Text Rendering](Text-Rendering)** - signs and labels that read right, accents included
- **[Editing](Editing)** - changing a picture with Edit Turbo: one picture, two pictures, a painted area
- **[Changing the Shape](Changing-the-Shape)** - a portrait made landscape, with the model drawing the sides
- **[LoRAs](LoRAs)** - the turbo LoRA for Dev, and LoRAs from diffusers trainers such as ForceEdit
- **[Changelog](Changelog)** - what each version brought

## About the pictures

Unless a picture says otherwise, they were made on an **RTX 2070 (8 GB)**, which Forge Neo runs in float16, with the INT8 files from [Comfy-Org/Fibo-2.0](https://huggingface.co/Comfy-Org/Fibo-2.0), the `qwen3vl_4b_int8_convrot` text encoder and `flux2-vae`, sampler Euler, schedule Simple, seed 42. Times include the whole generation as the WebUI reports it. A newer card will be faster.

The FIBO 2.0 weights are © BRIA AI under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) license: non-commercial use only.
