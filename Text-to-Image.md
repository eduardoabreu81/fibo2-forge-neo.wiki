# Text to Image

FIBO 2.0 runs in txt2img like any other model: pick the checkpoint, write the prompt, press Generate.

## Plain prompts or VGL captions

FIBO 2.0 was trained on long JSON captions that Bria calls VGL: `short_description`, `objects` (each with its description, location, size, pose, clothing...), `background_setting`, `lighting`, `aesthetics`, `photographic_characteristics`, `style_medium`, `text_render` and more - see [Bria's VGL docs](https://docs.bria.ai/vgl).

- Paste a JSON caption into the prompt, or write plain sentences - both work
- Empty fields and scores are dropped before the model reads the caption, as in training
- Leave the negative prompt empty: that is the "null caption" the model was trained with
- **sd-dynamic-prompts** can stay on: it takes the `{ }` out of a JSON caption, and the extension puts them back before the model reads it. The infotext shows the caption without its `{ }`, but the model gets it whole

Long, detailed descriptions are what the model knows best. A short sentence works, but a few lines about the subject, the place, the light and the camera give much better pictures.

## Names or descriptions

![Hatsune Miku by name and described in a VGL caption](images/name-vs-description.jpg)

FIBO 2.0 does not know characters by name. Asked for *Hatsune Miku singing on a concert stage*, Edit Turbo drew an unrelated brown-haired girl and wrote the name on the screens. Described in a VGL caption - very long turquoise twin tails, grey sleeveless top with a turquoise tie, black skirt, thigh-high boots, headset microphone - she came out right, in 20 seconds.

The same goes for styles and places: describe what they look like instead of naming them.

## Placing things

![An apple and a mug in opposite corners, and the same caption with the locations swapped](images/locations.jpg)

Each object of a VGL caption has a `location` in words and a `relative_size`, and the model puts things there:

```json
"objects": [
  {"description": "A single shiny red apple with a short brown stem.", "location": "top-left", "relative_size": "small"},
  {"description": "A blue ceramic coffee mug.", "location": "bottom-right", "relative_size": "small"}
]
```

- Locations: `"center"`, `"top-left"`, `"bottom-right"`, `"bottom-right foreground"`...
- Sizes: `"small"`, `"medium"`, `"large within frame"`
- Swap two locations and the things swap places, as above

Locations work in words only. Bria's documentation also shows a `bounding_box` with numbers, but the model does not seem to have been trained on it.

> [!Note]
> In the left picture the mug has two handles: Edit Turbo makes small mistakes like that now and then in text-to-image. Dev, with more steps, makes fewer.
