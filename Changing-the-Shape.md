# Changing the Shape

Give a picture another shape - a portrait made landscape, for example. The picture keeps its place in the middle, the model draws the rest of the scene on the sides, and the person stays the same.

![A portrait, and the same picture made 16:9 in txt2img and in img2img](images/shape-portrait-to-wide.jpg)

Both with Edit Turbo, 4 steps, CFG 1, and the prompt *Extend the scene into the grey areas on both sides, continuing the cobblestone street and the old shop fronts. Keep the woman exactly as she is.*

## In txt2img

1. Add the picture through **ImageStitch**
2. Set the size sliders to the new shape - 1424x800 for 16:9
3. Say what to draw on the sides, as in the prompt above

60 seconds on an 8 GB card.

## In img2img

1. Put the picture in img2img and pick **Resize and fill**
2. Set the new size

The sides that Resize and fill would cover with stretched edges are drawn by the model instead. 43 seconds.

## Cropping instead

![A portrait, and the same picture cropped to 16:9](images/shape-crop.jpg)

To get the old behavior - the picture cropped to the sliders' shape - turn off **Settings → Extensions → FIBO 2 → [FIBO 2] Reference Sets the Size**. A picture whose shape is close to the sliders' (within about 5%) is always used as it is.

## With a painted area: order matters

With **Inpaint** you can change a painted area and draw the sides at the same time. Put the extension first in the prompt:

![The sweater painted green with the left side left grey, and with both sides drawn](images/shape-prompt-order.jpg)

- *Make her sweater dark green, and extend the street scene into the grey areas on both sides.* - the sweater changed, but the left side stayed grey (the same with other seeds)
- *Extend the scene into the grey areas on both sides, continuing the cobblestone street and the old shop fronts, and make her sweater dark green.* - both sides drawn and the sweater changed

## Dev

It works with Dev too, but the edit needs Dev's 50 steps: on an 8 GB card that is about 35 minutes, against under a minute with Edit Turbo.
