# Editing

Edit Turbo changes a picture following an instruction, and keeps the rest of it.

1. Load **Edit Turbo** and put the picture in **img2img**
2. Write what to change: `Add a red knitted scarf around the neck of the fox in <image_1>.`
3. Set **Denoising strength** to 1, **Steps** to 4 and **CFG** to 1
4. Use **Crop and resize** with a size of about 1 megapixel in the picture's proportions (1024x1024 for a square picture, 1216x896 for 4:3). At other sizes an edit can zoom in on what changes or lose detail; the console says which size to use

The picture is `<image_1>` in the instruction. Saying "the fox" alone works too, but naming the picture helps when there are several.

![A fox and the same fox with a red knitted scarf](images/edit-scarf.jpg)

38 seconds. The scarf is added and the fox, the snow and the trees stay as they were. With the same seed the same edit gives the same picture every time.

## What works best

**Adding, removing and swapping things** - clothes, objects, colors - is what Edit Turbo does best.

**Changing the light of the whole scene** works too:

![A fox courier over a fantasy city by day, the edit to night before version 0.6.2, and the edit now](images/edit-light.jpg)

*Change the day to night: a dark starry sky with a full moon, and the windows of the city lit. Keep the fox, its jetpack and the parcel exactly as they are.* The sky, the city and its windows changed and the fox stayed, with two pictures and several seeds. The light on the fox stays the daylight of the picture, and the model can draw two moons. Edit Turbo, 4 steps, on an A40.

## Any seed works

Before version 0.6.2, an edit with the seed and size that had made its picture came out harsher, and an edit of the whole scene half done, as in the middle picture above: it started from the very noise the picture had grown from. The extension now shuffles the noise of every edit, so any seed works, also that one. The same seed and picture still give the same edit.

The pictures further down this page and the scarf above were made before that, with seed 42. If your own edits look harsh, or the light of a scene barely changes, update the extension.

## Say exactly what to change

The model does what the words say, so name the part of the picture you mean:

![A portrait, the same portrait with "replace the street behind her", and with "change the background"](images/edit-background-prompt.jpg)

- *Replace the street behind the woman in <image_1> with a sunny beach and the sea* - the model read "the street" as the street itself: half the picture became a beach and the rest stayed, with flower boxes and a lamp left hanging in the sky
- *Change the background of <image_1> to a sunny beach with the sea, keeping the woman exactly as she is* - the whole background was replaced and the woman stayed the same

Asking for the **background** works with ImageStitch too:

![A woman in Kyoto, and the same woman on a tropical beach](images/edit-new-background.jpg)

*Change the background to a sunny tropical beach with palm trees and the sea*, from a 1024x1024 picture into a 1424x800 one, in 39 seconds.

## Two pictures (ImageStitch)

Add more pictures with **ImageStitch**: the img2img picture is `<image_1>`, the ones you add are `<image_2>`, `<image_3>`...

![A fox, a bakery, and the fox asleep in front of the bakery](images/edit-two-pictures.jpg)

*Put the sleeping fox from <image_1> on the sidewalk in front of the bakery in <image_2>, next to the chalkboard. Keep the bakery, the shop sign and its text exactly as they are.* The fox was placed where asked, and the sign and the chalkboard kept their text.

Each extra picture is given to the model at about 1 megapixel, as upstream does, so it costs time: on an 8 GB card this edit took almost 10 minutes, against 40 seconds with one picture.

You can also edit from **txt2img**: add the picture through ImageStitch. With one picture the result comes out at about 1 megapixel in its proportions (the console says which size it used); with sliders of another shape, see [Changing the Shape](Changing-the-Shape).

## A painted area (Inpaint)

![A woman in a cream trench coat, and the same picture with a red wool coat](images/edit-masked.jpg)

To change only part of the picture, use **Inpaint**: paint the area, write the change (*Change her trench coat to a bright red wool coat.*) and set Denoising strength to 1. The painted area is greyed out for the model, as in Bria's pipeline, and the rest stays as it was. 50 seconds.

## More

- A JSON prompt can carry the instruction too: `{"edit_instruction": "...", "short_description": "...", ...}`
- For plain image-to-image, turn editing off under **Settings → Extensions → FIBO 2 → [FIBO 2] Enable Reference**
- LoRAs made for Edit Turbo, such as ForceEdit, change how much of the picture an edit keeps - see [LoRAs](LoRAs)
