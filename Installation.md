**English** · [Deutsch](Installieren)

## Windows

1. Download [`cutline-windows-x64-setup.exe`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64-setup.exe).
2. Run it. The installer needs no admin rights. It adds Cutline to the Start menu and opens `.cutline` files with it.
3. Start Cutline. A short introduction asks what you make and suggests matching tools; you can skip it.

Everything Cutline needs is included. If you prefer not to install anything, take the portable [`cutline-windows-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64.zip), unpack it and start `cutline.exe`.

> Windows may show a "Windows protected your PC" notice the first time, because the installer is not signed by a paid certificate. Choose **More info → Run anyway**. Each download comes with a `.sha256` file if you want to check it. If the installer stops with "Error 4551", see [Troubleshooting](Troubleshooting#windows).

## Linux

1. Download [`cutline-linux-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-linux-x64.zip) and unpack it.
2. Run `./cutline`.

FFmpeg comes with Cutline, in the `ffmpeg` folder next to the program. If you remove that folder, Cutline uses the FFmpeg of your system, which must be version 7 or newer. Without a usable graphics card, for example in a virtual machine, shader transitions fall back to a simple one.

## macOS (preview)

For Macs with Apple Silicon (M1 or newer), macOS 11 or newer. This version is a preview: it is built and tested automatically, but has not been tried by hand on a real Mac yet. Please [report](https://github.com/zqqqqx/cutline/issues/new/choose) what does not work.

1. Download [`Cutline-macos-arm64-app.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/Cutline-macos-arm64-app.zip) and unpack it.
2. Move **Cutline** to your Applications folder and open it.
3. macOS blocks the first start, because the app is not signed with a paid Apple certificate. Open **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**. This is needed once.

FFmpeg comes with Cutline, inside the app. The first time you record a voiceover, macOS asks whether Cutline may use the microphone.

## AI models

Captions and background removal use models that run on your computer. They are not part of the download, so the installer stays small. Get the ones you need under **Settings → Models (local AI)**:

![Models in the settings](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/settings-models.jpg)

| Model | What it is for |
|---|---|
| ONNX Runtime | Needed by Parakeet and background removal |
| Parakeet TDT 0.6B v3 | Captions in 25 European languages with word timing |
| Whisper Base | Captions in 99 languages, used when Parakeet does not cover the language |
| RobustVideoMatting | Cut out people without a green screen |
| SAM 2.1 Tiny | Cut out any object by clicking on it |
| Graphics card acceleration (Windows) | Faster object tracking on the graphics card (DirectML) |

## Updates

Cutline checks for a new version at startup and shows what changed in plain words. When it finds one, the update window opens once by itself; **Later** closes it. You decide whether to install it. **Don't show again** stops the window from opening by itself. You can switch the check and the window off under **Settings → Updates**.

## Uninstall

Windows: **Settings → Apps → Cutline → Uninstall**. Your projects and settings stay in `%APPDATA%\Cutline` until you delete that folder yourself.

Next: [Your first video](Your-first-video)
