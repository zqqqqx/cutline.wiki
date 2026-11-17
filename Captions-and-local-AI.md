Everything on this page runs on your computer. Nothing is uploaded, and Cutline contains no generative AI: it does not invent pictures, voices or text.

The models are a separate download – see [Installation](Installation#ai-models).

## Automatic captions

![The Captions tab](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/captions.jpg)

1. Open the **Captions** tab.
2. Choose the **Source**: the whole project or only the selected clip.
3. Pick a **Style** – classic, bold, word by word, in a box and more.
4. Click **Generate captions**.

The captions appear as clips on a text track. Click one to correct a word; drag its edges to change the timing.

| Setting | Meaning |
|---|---|
| **Speech recognition** | *Automatic* uses Parakeet for the 25 European languages it knows and Whisper for all others. You can force either one. |
| **Language** | *Automatic* detects it. Set it by hand if a short clip is recognized wrongly. |

You can also import an existing `.srt` file or add captions by hand. On export, captions can be burned into the picture, saved next to the video as an SRT or VTT file, or both.

## Remove a background

Select a video clip and open **Smart → Remove background**. Cutline cuts out the person without a green screen. You can blur the background, replace it with a color, or put an outline around the person. For a real green screen, use **Chroma key** in the same tab and pick the color with the eyedropper.

## Clean up sound

In the **Audio** tab of a clip: **Reduce noise**, remove **Hum**, **Rumble & wind** and **Clicks**, and **Enhance voice**. See [Audio](Audio).

## More helpers in the Smart tab

| Helper | What it does |
|---|---|
| **Stabilize** | Steadies shaky footage. |
| **Auto reframe** | Follows the subject when you turn a wide video into 9:16. |
| **Split scenes** | Cuts a long file at every scene change. |
| **Reduce noise / Remove flicker** | Cleans up dark or flickering footage. |

**Track object** follows something that moves through the picture, and beat detection lets clips snap to the beat of your music.
