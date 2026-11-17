![The Quick Actions menu](https://raw.githubusercontent.com/zqqqqx/cutline/main/docs/images/tools.jpg)

The lightning icon above the tracks opens **Quick Actions**: one click for jobs that otherwise take an evening. Each action is one undo step, so you can try it and take it back with <kbd>Ctrl</kbd>+<kbd>Z</kbd>. An entry is gray when the current selection does not fit – for example, the sound actions need a clip with sound.

## Sound and speech

| Action | What it does |
|---|---|
| **Remove pauses (jump cuts)** | Finds the silent parts of the selected clip and cuts them out. |
| **Remove filler words (uh, um)** | Lets the local speech model find filler words and cuts them out. Needs a caption model, see [Installation](Installation#ai-models). |
| **Lower music under speech (auto-ducking)** | Turns the music down while someone speaks and back up in the gaps. |
| **Find highlights (loud moments → markers)** | Sets a marker at every loud moment of a long recording, so you can jump from one to the next. |

## Several recordings

| Action | What it does |
|---|---|
| **Sync selection by audio** | Lines up recordings of the same moment – camera, screen, separate microphone – by their sound. |
| **Start multicam edit** | Plays the synced recordings together; press <kbd>1</kbd>–<kbd>9</kbd> while it plays to cut to that camera. |
| **Import speaker recordings** | Brings in recordings with one audio file per speaker, each on its own track. |

## Picture and format

| Action | What it does |
|---|---|
| **Zoom punch-in at the playhead** | A short zoom to stress a moment. |
| **Vertical layout (9:16, facecam on top)** | Rebuilds a wide recording for Shorts, TikTok and Reels: gameplay or screen below, your camera on top. |
| **Export thumbnail (current frame)** | Saves the picture at the playhead as a PNG. |
| **Create recap from markers** | Builds a short version from the parts you marked. |
