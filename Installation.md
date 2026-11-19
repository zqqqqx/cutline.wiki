## Windows

1. Download [`cutline-windows-x64-setup.exe`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64-setup.exe).
2. Run it. The installer needs no admin rights. It adds Cutline to the Start menu and opens `.cutline` files with it.
3. Start Cutline. A short introduction asks what you make and suggests matching tools; you can skip it.

Everything Cutline needs is included. If you prefer not to install anything, take the portable [`cutline-windows-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64.zip), unpack it and start `cutline.exe`.

> Windows may show a "Windows protected your PC" notice the first time, because the installer is not signed by a paid certificate. Choose **More info → Run anyway**. Each download comes with a `.sha256` file if you want to check it. If the installer stops with "Error 4551", see [Troubleshooting](Troubleshooting#windows).

## Linux

1. Download [`cutline-linux-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-linux-x64.zip) and unpack it.
2. Install FFmpeg 7 or newer with your package manager (FFmpeg 8 if you want Whisper captions).
3. Run `./cutline`.

The FFmpeg of Debian 13 works. Ubuntu 24.04 and older ship a version that is too old; Cutline tells you so at startup. Without a usable graphics card, for example in a virtual machine, shader transitions fall back to a simple one.

## AI models

Captions and background removal use models that run on your computer. They are not part of the download, so the installer stays small. Get the ones you need under **Settings → Models (local AI)**:

![Models in the settings](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/settings-models.jpg)

| Model | What it is for |
|---|---|
| ONNX Runtime | Needed by Parakeet and background removal |
| Parakeet TDT 0.6B v3 | Captions in 25 European languages with word timing |
| Whisper Base | Captions in 99 languages, used when Parakeet does not cover the language |
| RobustVideoMatting | Cut out people without a green screen |

## Updates

Cutline checks for a new version at startup and shows what changed in plain words. You decide whether to install it. You can switch the check off under **Settings → Updates**.

## Uninstall

Windows: **Settings → Apps → Cutline → Uninstall**. Your projects and settings stay in `%APPDATA%\Cutline` until you delete that folder yourself.

Next: [Your first video](Your-first-video)
