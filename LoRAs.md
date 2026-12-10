# LoRAs

Put LoRAs in `models/Lora` and add them to the prompt as usual: `<lora:name:1>`. FIBO 2 loads LoRAs in Comfy-Org's format and, from v0.3.3, LoRAs made with diffusers / PEFT trainers.

## Turbo LoRA: Dev in 4 steps

Comfy-Org's turbo LoRA turns Dev into a 4-step model. Download `fibo_2.0_turbo_lora_avg_rank_270_bf16` (2 GB) from the `loras` folder of [Comfy-Org/Fibo-2.0](https://huggingface.co/Comfy-Org/Fibo-2.0), add `<lora:fibo_2.0_turbo_lora_avg_rank_270_bf16:1>` to the prompt and set **Steps** to 4 and **CFG** to 1.

![Edit Turbo, and Dev with the turbo LoRA](images/turbo-lora.jpg)

With the same seed, Dev with the LoRA gives nearly the same picture as Edit Turbo, in about the same time. It works with the GGUF Dev too:

![Dev INT8 and Dev GGUF, both with the turbo LoRA](images/turbo-lora-gguf.jpg)

## ForceEdit: edits that keep more of the picture

[ForceEdit](https://huggingface.co/ming0531/ForceEdit) (`fibo_20_edit_turbo`) is a LoRA for Edit Turbo, trained to keep more of the original picture in an edit. Download `pytorch_lora_weights.safetensors` from its `fibo_20_edit_turbo` folder, give it a name you will recognize (we used `forceedit_fibo_20_edit_turbo.safetensors`) and add `<lora:forceedit_fibo_20_edit_turbo:1>` to the prompt. Its author recommends strength 1.

It is trained in the diffusers format, which Forge Neo skipped with "LoRA mismatch" before v0.3.3 ([issue #6](https://github.com/eduardoabreu81/fibo2-forge-neo/issues/6)).

### Local changes: it keeps the rest of the picture

![A portrait, the jacket edit without the LoRA, and with ForceEdit](images/forceedit-jacket.jpg)

*Change the mustard sweater of the woman in <image_1> to a light blue denim jacket.* Without the LoRA the edit works but the picture drifts: the framing shifts, the skin gets more saturated, and a white top appears under the jacket. With ForceEdit the framing, the face and the background stay closer to the input.

![Face crop of the same three pictures](images/forceedit-jacket-face.jpg)

Measured as the mean pixel difference from the input (out of 255): the face went from 14.5 without the LoRA to 11.2 with it, the background from 6.2 to 2.7.

### Large changes: it holds them back

![A portrait, the background edit without the LoRA, and with ForceEdit](images/forceedit-background.jpg)

*Change the background of <image_1> to a sunny beach with the sea, keeping the woman exactly as she is.* Edit Turbo alone replaces the whole background. With ForceEdit at strength 1 the street stays and the sea only shows through a gap.

The weaker the LoRA, the more of a large edit comes through:

![The beach and jacket edit without the LoRA, with ForceEdit at 0.5 and at 1](images/forceedit-strength.jpg)

Here the prompt asked for a beach and a denim jacket. The jacket came out at every strength; the beach went from half the picture without the LoRA, to a little water at 0.5, to none at 1.

**In short:** use ForceEdit for local changes - clothes, objects, colors - where you want the rest of the picture kept. For a new background or a new scene, leave it off or lower its strength.

## Other diffusers / PEFT LoRAs

LoRAs that train the attention layers under their diffusers names (`to_q`, `to_k`, `to_v`, `to_out.0`) load from v0.3.3. If a LoRA is still skipped with "LoRA mismatch", [open an issue](https://github.com/eduardoabreu81/fibo2-forge-neo/issues) with a link to it.
