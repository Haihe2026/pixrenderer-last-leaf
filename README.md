# The Last Leaf

![A red orchard truck coasts to a stop. A maple leaf comes to rest on the dog's nose.](preview.gif)

[Watch the silent short](demo.mp4) · [Final print](example.png) · [中文](README.zh-CN.md) · [Prompt studies](prompts.md)

Two trees rush past. A floppy ear settles as the wheels slow. Can you spot the leaf before the dog does?

## Take the wheel

Download the ZIP, unpack it and open **index.html** in a desktop browser. It works offline. Press **Play**, then drag the frame control to 120. Use **Split** and move the second slider across the sun, the leaf and the cab. All three should stay in place across the seam.

- **Frame PNG** saves what you see, including a split if selected.
- **Structure MP4** renders the full grayscale drawing sequence with simplified tones and no paper texture. It is a drawing guide, not measured depth.
- **Paint MP4** renders the same movement in color. Both buttons start at zero and return to the frame you left. Video export needs WebCodecs with H.264 encoding. Use recent desktop Chrome. If encoding is unavailable, use the frame button and [ready-made film](demo.mp4).

The art, motion and exports are original JavaScript and Canvas work. We made this as input material for [PixRenderer](https://huggingface.co/Enderfga/PixRenderer). We did not run the model. The film shows the target animation drawn in code.

## Try a separate render

1. Export **Structure MP4**. Keep [the painted opening](after.png) beside it. [The monochrome opening](before.png) lets you check alignment. Both PNGs depict frame 0. The leaf lands near the end.
2. In a separate installation of the [authors’ renderer](https://github.com/Enderfga/PixRenderer), place structure.mp4 and after.png in its root. Save only the first English prompt in [prompts.md](prompts.md) as leaf.txt there.
3. An optional command based on the upstream CLI follows. This step requires separate weights and GPU resources. The authors specify a 24 GB CUDA GPU for streaming and about 21 GB of initial model downloads including the text encoder. Review the upstream license and setup first.

```sh
python scripts/render.py --structure structure.mp4 --first-frame after.png --prompt leaf.txt --seed 37 --out orchard.mp4
```

The input is 1280 × 704, 24 fps, 189 frames (7.875 seconds). That fits [one block of 9 and fifteen of 12](https://github.com/Enderfga/PixRenderer/blob/main/docs/streaming.md). Check whether the paws stay on the sill after both tree crossings. Compare frames 120 and 188 for the leaf's path. Generated results can vary.

## Make a still comparison

Open [Teruns Before & After](https://teruns.com/before-after-studio?utm_source=github&utm_medium=last_leaf&utm_campaign=before-after-studio&utm_content=before-after-studio) and load **before.png** and **after.png**. Try Side by side and fit the entire pictures. This online tool compares stills. Run the animation locally. Explore [more motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples).

[MIT](LICENSE) covers this original example. Keep the notice when reusing it. External models and software have their own terms.
