# Through the Garden Gate

![A green rose gate slides aside to reveal a red bicycle. A butterfly lands on the nose of the cat in its basket.](preview.gif)

[Watch the silent short](demo.mp4) · [Prompt notebook](prompts.md) · [中文](README.zh-CN.md)

How much of a bicycle can you see through a garden gate? Follow the rear spokes as the gate opens. Keep an eye on the passenger when the butterfly arrives.

This is an original Canvas animation and a small, reproducible test for **visible and amodal segmentation**. The artwork and masks come from the same drawing code. We did not run a model.

## Find the missing spokes

Download the ZIP, unpack it, and open **index.html** in a browser. It works offline.

1. Start on **Scene**. Press **First frame** and inspect the rear wheel.
2. Switch between **Visible**, **Whole** and **Hidden**. The time and gate position stay fixed. White marks the selected bicycle pixels.
3. Drag the picture to the left or use **Gate**. Try 26%, then press **Open gate**. In Hidden view, an entirely black image means that nothing remains covered.
4. **Save PNG** exports the current view at 1280 × 720. **Play** follows the animated gate again. The film runs for 5.5 seconds at 24 fps.

| Closed · input | Open · same instant |
| --- | --- |
| [![Bicycle behind a gate](before.png)](before.png) | [![Full bicycle at the same instant](after.png)](after.png) |

[Inspect the complete bicycle mask](example.png)

The full bicycle includes the attached rack, kickstand, bell, basket and both wheels. The cat and butterfly are separate. Look for black air gaps between white spokes. Filling the wheel with a solid disk loses that detail.

## Try an image comparison

Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=garden_bicycle&utm_campaign=before-after-studio&utm_content=before-after-studio), load the closed and open PNGs, choose **Side by side**, fit both images, and export. The studio compares stills. Use the local page for the animated gate and masks.

[Explore more hands-on motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

## Model context

[MatatabiAI’s Ideogram 4.6 Schematic LoRA](https://huggingface.co/MatatabiAI/ideogram-4.6-schematic-lora) describes two tasks that use one segmentation adapter. One asks which bicycle pixels are visible. The other asks where the bicycle continues behind the fence. Our [notebook](prompts.md) gives an original target description and a way to check the difference.

The [MIT license](LICENSE) covers the original code, drawings and renders in this repository. The model card marks the separate adapter as non-commercial. We include no weights, author samples or external workflows. Check the author’s and base model’s terms before any independent use.
