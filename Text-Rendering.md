# Text Rendering

FIBO 2.0 can write signs, labels and posters that read right. Put the words in the `text_render` field of a VGL caption:

```json
"text_render": [
  {"text": "FIBO 2 ON FORGE NEO", "location": "center", "size": "large", "color": "cream", "font": "hand-painted sans-serif"},
  {"text": "FRESH BREAD", "location": "bottom-right", "size": "small", "color": "white", "font": "chalk handwriting"}
]
```

![A bakery sign with text_render, and a Brazilian bakery with accented words](images/text-rendering.jpg)

Both pictures: Dev, 30 steps, CFG 5, about 3 minutes each.

## How it works

From the middle of the generation on, the text encoder also sees a picture of each text, drawn in plain letters - Bria's pipeline does the same. That is what keeps the spelling right.

## Accents

Accented letters are drawn with the fonts Bria's training used (Aileron, DejaVu Sans), which come with the extension. In the right picture `CAFÉ COM LEITE` came out right; in `PÃO DE QUEIJO` the tilde landed on the O. A tilde or an accent can still land on the wrong letter now and then: try another seed.

## Without text_render

Words in quotes in a plain prompt often come out right too - our first sign test ran as plain text by accident (see [Text to Image](Text-to-Image) about sd-dynamic-prompts) and the sign read correctly. `text_render` is the reliable way, and the one that handles several texts at once.
