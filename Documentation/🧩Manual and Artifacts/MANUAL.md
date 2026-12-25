# youtube-editor — operator manual

← [Repo README](../../README.md)

## Purpose

youtube-editor builds narrated picture documentaries. A project folder holds one folder for each episode. A library folder holds the pictures. The editor cuts each shot on the words of the voice.

## Before you start

- Install Python 3, ffmpeg, ImageMagick and OpenCV (`python3-opencv`).
- For a local voice, put Piper in `.tts/bin/piper` and its voices in `.tts/voices/`.
- As an alternative, set `APK_VOICE_BUS` to a broker with a voice_synth worker, and install `paho-mqtt`.
- Make a project folder with a `style.json` file and one `Episode N - Title` folder for each episode.

## Start the editor

1. Set `APK_VIDEO_PROJECT` to the project folder.
2. Set `APK_VIDEO_LIBRARY` to the picture folder.
3. Run `python3 editor.py`.
4. The browser opens `http://127.0.0.1:8767/editor/script-editor.html`.
5. To prevent this, add `--no-browser`.

If you do not set the folders, the code uses `../YOU_TUBE` and `../2026`.

## The screen

![The episode editor page with no project data](../%F0%9F%93%B8Shots/episode-editor.png)

This picture shows the page without a server and without episode data. The top bar has the episode list, the title, the transport and the save and render buttons. The black area is the picture. The right panel shows the properties of the selected shot. The bottom area is the timeline with the rows Chap, Titles, V2, V1, B-roll, Script and A1.

## Edit an episode

1. Select an episode in the list at the top.
2. Press Space to play.
3. Drag a shot onto a different shot to move it.
4. Drag the right edge of a shot to hold it longer.
5. Click a word to cue the selected shot on that word.
6. Press Ctrl+S to save.

The editor renders the episode in the background 20 seconds after your last change.

CAUTION: A save stops the render that runs now. The saved episode goes first. The stopped episode goes next.

## Build without the page

1. Run `python3 build_series.py --no-video` to make the plans and pages only.
2. Run `python3 build_series.py --episode 2.1` to render one episode.
3. Run `python3 build_series.py --edl FILE` to render from a saved EDL.

The build stops if a picture that the script names is not there.

## Record your own voice

1. Make a WAV file for the beat.
2. Name it `NN.wav`, where `NN` is the beat number.
3. Put it in the `vo/recorded/` folder of the episode.
4. Plan the episode again.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `Missing media:` and the build stops | A named picture is not in the library or project | Correct the path in the episode file. |
| "Opened from disk: Save downloads edits.json" | The page runs without `editor.py` | Start `editor.py`, or put `edits.json` in the episode folder. |
| "busy: plan episode N" | A plan runs now | Wait, then try again. |
| "Episode N is rendering now" | The render makes its own plan | Wait for the render to end. |
| Silent voice | No recording, no broker and no Piper | Install Piper or set `APK_VOICE_BUS`. |
| "the EDL was saved by a newer editor" | The edit block version is larger than 1 | Update this repo. |

## Limits

- The web server listens on `127.0.0.1` only. It has no password.
- One episode renders at a time.
- A new title renames the episode folder on the next build.
- Voices, face models, caches and rendered video are not in git.
