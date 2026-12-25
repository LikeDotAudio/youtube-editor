# Contracts — youtube-editor

← [Repo README](../../README.md)

## Command lines

| Command | Arguments | Kept at |
|---|---|---|
| `python3 editor.py` | `--no-browser`, `--preview JOB.json` | `editor.py:123` |
| `python3 build_series.py` | `--no-video`, `--episode N`, `--jobs N` (6), `--edl FILE` | `build_series.py:237` |
| `python3 ops.py --preview JOB.json` | `{ep, shots, out}` | `ops.py:567` |

## HTTP (standalone server, 127.0.0.1:8767)

| Route | Method | Calls | Kept at |
|---|---|---|---|
| `/editor/…`, `/<mount>/…`, other | GET | editor files, project files, library files | `editor.py:40` |
| `/editor/spript editor.html` | GET | 301 to `script-editor.html` | `editor.py:72` |
| `/editor/editor_data.js` | GET | `window.EDITOR_DATA = {episodes}` | `editor.py:77` |
| `/api/ping`, `/api/job`, `/api/queue` | GET | `ping`, `job_state`, `queue_state` | `editor.py:85` |
| `/api/delta?ep=`, `/api/history?ep=`, `/api/ls?path=` | GET | `delta`, `history`, `ls` | `editor.py:91` |
| `/api/title?ep=` (body: text) | POST | `title` | `editor.py:104` |
| `/api/preview?ep=` (body: shots) | POST | `preview` | `editor.py:106` |
| `/api/suggest` `{near, beat, query, exclude, used}` | POST | `suggest` | `editor.py:108` |
| `/api/edits?ep=&later=1` (body: edits) | POST | `save_edits` | `editor.py:113` |
| `/api/queue` `{all}` or `{ep}` | POST | `queue` | `editor.py:115` |
| `/api/run?ep=&mode=plan\|render` | POST | `run` | `editor.py:117` |

A refusal is `{error}` with the status of `ops.OpError`.

## Exported functions (`ops.py`)

The list with shapes is in the module header, `ops.py:6`. `OpError(status, message, code)` is at `ops.py:40`. `editor.py` and the APK.audio worker of EDITORS.Video call these functions.

## MQTT (voice only, `voice_bus.py`)

| Topic | Direction | Payload | Kept at |
|---|---|---|---|
| `APK.audio/System/Protocols/voice_synth/outgoing/job` | publish, QoS 1, not retained | `{job_id, op: "speak", text, voice, length_scale, sentence_silence}` | `voice_bus.py:69` |
| `…/voice_synth/incoming/result` | subscribe | `{job_id, ok, result: {url, seconds}, error, problem}` | `voice_bus.py:65` |

The WAV is fetched with `GET APK_FILE_STORE + url`. The url must match `/api/files/…` (`voice_bus.py:19`). Output is 16-bit mono at 22050 Hz.

## Environment variables

| Name | Meaning | When unset | Kept at |
|---|---|---|---|
| `APK_VIDEO_PROJECT` (or `WBS_SERIES`) | project folder | `../YOU_TUBE` | `paths.py:25` |
| `APK_VIDEO_LIBRARY` (or `WBS_ARCHIVE`) | picture library | `../2026` | `paths.py:26` |
| `APK_VIDEO_STATE` | logs, render queue, caches | this folder | `paths.py:27` |
| `APK_VOICE_BUS`, `APK_VOICE_BUS_PORT` | broker `host[:port]` | Piper | `voice_bus.py:30` |
| `APK_VOICE_BUS_TIMEOUT` | seconds for each piece | 600 | `voice_bus.py:42` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | broker login | none | `voice_bus.py:51` |
| `APK_FILE_STORE` | where the WAV is read | `http://Storage-Portal` | `voice_bus.py:96` |
| `APK_TTS_DIR` | Piper and voices | `.tts/` | `video.py:38` |
| `APK_VIDEO_MODELS` | face cascades | `.models/`, then OpenCV | `video_parts/people.py:9` |

## Files

| File | Shape | Kept at |
|---|---|---|
| `<project>/style.json` | `series`, `project`, `library`, `heuristics`, `look`, `pace`, `camera`, `mix`, `voice`; all keys optional | `style.py:1`, `video.py:49` |
| `<project>/titles.json` | `{"<num>": "title"}`, title ≤ 120 characters | `ops.py:167` |
| `Episode N - Title/episode.py` | the script, timeline and pictures of one episode | `build_series.py:120` |
| `…/edl.json` | `fps, duration, voice, dissolve, fade, beats, events, broll, moves` | `video_parts/edl.py:5` |
| `…/episode.edl`, `…/<episode>.edl` | CMX 3600 plus the edit block | `edl_file.py:53` |
| `…/edits.json` | `beats, shots, add, order` | `ops.py:382` |
| `…/edl_delta.json`, `…/history/<time>/` | the last change and the old versions | `edl_history.py:142` |
| `…/video/render_state.json` | the render checklist | `video_parts/episode.py:60` |
| `APK_VIDEO_STATE/render_queue.json` | `{order, pending, last}` | `ops.py:253` |

## The edit block

```text
* APK-VIDEO-EDIT 1 <payload bytes>
* <base64 of UTF-8 JSON, 76 characters a line>
* APK-VIDEO-EDIT-END
```

The payload is `{"format": "apk-video-edit", "version": 1, "episode", "num", "edits"}` (`edl_file.py:49`). The twin reader is `js/edlFile.js` in EDITORS.Video. A change here needs the same change there.

## Standards

- CMX 3600 edit decision list, non-drop frame (`video_parts/edl.py:34`).
