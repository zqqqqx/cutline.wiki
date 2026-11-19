![The export window](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/export.jpg)

**Export** at the top right, or <kbd>Ctrl</kbd>+<kbd>E</kbd>.

## The quick way

Choose a **Platform** and click **Export**. Cutline sets resolution, codec, quality and frame rate to what that platform expects:

| Platform | Presets |
|---|---|
| YouTube | 1080p, 1440p, 4K |
| Shorts, TikTok, Reels | 1080×1920 |
| Instagram | post, 1080×1350 |
| Twitch | clip, 1080p60 |

If the project's aspect ratio does not match the platform, Cutline warns you before it starts. Switch the project to 9:16 with [Quick Actions → Vertical layout](Quick-Actions).

## The settings

| Setting | Notes |
|---|---|
| **Format** | MP4 for almost everything. MOV, MKV, WebM and GIF are there too; WAV, MP3, M4A and FLAC export sound only. |
| **Resolution** | *Project* keeps what you set for the project, up to 4K. |
| **Codec** | H.264 plays everywhere. HEVC and AV1 give smaller files, ProRes is for further editing. |
| **Quality** | *Recommended* is right for uploads. |
| **Frame rate** | Normally that of the project. |
| **Encoder** | *Software (best quality)* is preselected. A hardware encoder is much faster and slightly larger at the same quality. |
| **Loudness** | Brings the sound to the level streaming platforms expect. |

**Transparent video:** ProRes 4444 in MOV or VP9 in WebM keep transparency – for overlays, lower thirds and stream alerts.

**Captions:** burned into the picture as you see them in the player, and optionally saved next to the video as SRT and VTT files.

**Chapters:** your markers can be written as a chapter list for the video description.

**Only a part:** set an In/Out range (<kbd>I</kbd> / <kbd>O</kbd>) to export just that.

## Hardware encoding

Cutline uses the encoder of your graphics card – NVIDIA, Intel or AMD – or the one built into Windows. **Settings → Performance → Hardware encoding** chooses: automatic, one of the encoders found, or software.

If hardware encoding is unavailable only because the graphics driver is outdated, Cutline says so once. Updating the driver fixes it.

## Several exports in a row

**Add to queue** next to **Export** lines up another export while one is running – a second format, another name, or another project. Each entry takes a snapshot of the project at that moment, so you can keep editing or switch projects. The exports run one after another. **Menu → Exports** shows what is running and what is waiting; waiting entries can be removed there.

Waiting exports are not kept when you close Cutline.

## While it runs

The export runs in the background; you can keep working. **Menu → Exports** lists running and finished exports. The export always uses your original files, never the lighter preview copies.
