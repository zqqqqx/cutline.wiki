[English](Installation) · **Deutsch**

## Windows

1. Lade [`cutline-windows-x64-setup.exe`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64-setup.exe) herunter.
2. Starte die Datei. Der Installer braucht keine Administratorrechte. Er legt Cutline im Startmenü an und öffnet `.cutline`-Dateien damit.
3. Starte Cutline. Eine kurze Einführung fragt, was du machst, und schlägt passende Werkzeuge vor; du kannst sie überspringen.

Alles, was Cutline braucht, ist dabei. Wenn du lieber nichts installieren möchtest, nimm die portable [`cutline-windows-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-windows-x64.zip), entpacke sie und starte `cutline.exe`.

> Windows zeigt beim ersten Mal womöglich den Hinweis „Der Computer wurde durch Windows geschützt“, weil der Installer nicht mit einem kostenpflichtigen Zertifikat signiert ist. Wähle **Weitere Informationen → Trotzdem ausführen**. Zu jedem Download gibt es eine `.sha256`-Datei, falls du ihn prüfen möchtest. Wenn der Installer mit „Error 4551“ abbricht, lies [Fehlerbehebung](Fehlerbehebung#windows).

## Linux

1. Lade [`cutline-linux-x64.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/cutline-linux-x64.zip) herunter und entpacke sie.
2. Starte `./cutline`.

FFmpeg gehört zu Cutline und liegt im Ordner `ffmpeg` neben dem Programm. Wenn du diesen Ordner entfernst, nutzt Cutline das FFmpeg deines Systems, das mindestens Version 7 haben muss. Ohne brauchbare Grafikkarte, zum Beispiel in einer virtuellen Maschine, fallen Shader-Übergänge auf einen einfachen Übergang zurück.

## macOS (Vorschau)

Für Macs mit Apple Silicon (M1 oder neuer), ab macOS 11. Diese Fassung ist eine Vorschau: Sie wird automatisch gebaut und getestet, wurde aber noch nicht von Hand auf einem echten Mac ausprobiert. Bitte [melde](https://github.com/zqqqqx/cutline/issues/new/choose), was nicht funktioniert.

1. Lade [`Cutline-macos-arm64-app.zip`](https://github.com/zqqqqx/cutline/releases/latest/download/Cutline-macos-arm64-app.zip) herunter und entpacke sie.
2. Verschiebe **Cutline** in den Ordner „Programme“ und öffne es.
3. macOS blockiert den ersten Start, weil die App nicht mit einem kostenpflichtigen Apple-Zertifikat signiert ist. Öffne **Systemeinstellungen → Datenschutz & Sicherheit**, scrolle nach unten und wähle **Dennoch öffnen**. Das ist einmal nötig.

FFmpeg gehört zu Cutline und liegt in der App. Wenn du zum ersten Mal einen Sprecherkommentar aufnimmst, fragt macOS, ob Cutline das Mikrofon benutzen darf.

## KI-Modelle

Untertitel und Hintergrund entfernen nutzen Modelle, die auf deinem Computer laufen. Sie sind nicht Teil des Downloads, damit der Installer klein bleibt. Die, die du brauchst, holst du dir unter **Einstellungen → Modelle (lokale KI)**:

![Modelle in den Einstellungen](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/settings-models.jpg)

| Modell | Wofür es gut ist |
|---|---|
| ONNX Runtime | Wird von Parakeet und vom Entfernen des Hintergrunds gebraucht |
| Parakeet TDT 0.6B v3 | Untertitel in 25 europäischen Sprachen mit Wortzeiten |
| Whisper Base | Untertitel in 99 Sprachen, wird genutzt, wenn Parakeet die Sprache nicht abdeckt |
| RobustVideoMatting | Personen ohne Greenscreen freistellen |
| SAM 2.1 Tiny | Jedes Objekt per Klick freistellen |
| Grafikkarten-Beschleunigung (Windows) | Schnelleres Objekt-Tracking auf der Grafikkarte (DirectML) |

## Updates

Cutline sucht beim Start nach einer neuen Version und zeigt in einfachen Worten, was sich geändert hat. Findet Cutline eine, öffnet sich das Update-Fenster einmal von selbst; **Später** schließt es. Du entscheidest, ob du sie installierst. **Nicht mehr anzeigen** sorgt dafür, dass sich das Fenster nicht mehr von selbst öffnet. Die Prüfung und das Fenster kannst du unter **Einstellungen → Updates** abschalten.

## Deinstallieren

Windows: **Einstellungen → Apps → Cutline → Deinstallieren**. Deine Projekte und Einstellungen bleiben in `%APPDATA%\Cutline`, bis du den Ordner selbst löschst.

Weiter: [Dein erstes Video](Dein-erstes-Video)
