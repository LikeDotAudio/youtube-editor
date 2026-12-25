# Contracts — youtube-editor

← [Repo README](../../README.md)

## Command lines

| Command | Arguments | Kept at |
|---|---|---|
| `python3 editor.py` | `--no-browser`, `--preview JOB.json` | `editor.py:123` |
| `python3 build_series.py` | `--no-video`, `--episode N`, `--jobs N` (6), `--edl FILE` | `build_series.py:231` |
| `python3 ops.py --preview JOB.json` | `{ep, shots, out}` | `ops.py:567` |

## HTTP (standalone server, 127.0.0.1:8767)

| Route | Method | Calls | Kept at |
|---|---|---|---|
| `/editor/…`, `/<mount>/…`, other | GET | editor files, project files, library files | `editor.py:39` |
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
| `APK.audio/System/Protocols/voice_synth/outgoing/job` | publish, QoS 1, not retained | `{job_id, op: "speak", text, voice, length_scale, sentence_silence}` | `voice_bus.py:59` |
| `…/voice_synth/incoming/result` | subscribe | `{job_id, ok, result: {url, seconds}, error, problem}` | `voice_bus.py:56` |

The WAV is fetched with `GET APK_FILE_STORE + url`. The url must match `/api/files/…` (`voice_bus.py:24`, `:91`). Output is 16-bit mono at 22050 Hz.

## Environment variables

| Name | Meaning | When unset | Kept at |
|---|---|---|---|
| `APK_VIDEO_PROJECT` (or `WBS_SERIES`) | project folder | `../YOU_TUBE` | `paths.py:25` |
| `APK_VIDEO_LIBRARY` (or `WBS_ARCHIVE`) | picture library | `../2026` | `paths.py:26` |
| `APK_VIDEO_STATE` | logs, render queue, caches | this folder | `paths.py:27` |
| `APK_VOICE_BUS`, `APK_VOICE_BUS_PORT` | broker `host[:port]`; port 1883 when neither gives one | Piper | `voice_bus.py:31`, `:35` |
| `APK_VOICE_BUS_TIMEOUT` | seconds for each piece | 600 | `voice_bus.py:42` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | broker login | none | `voice_bus.py:51` |
| `APK_FILE_STORE` | where the WAV is read | `http://Storage-Portal` | `voice_bus.py:93` |
| `APK_TTS_DIR` | Piper and voices | `.tts/` | `video.py:38` |
| `APK_VIDEO_MODELS` | face cascades | `.models/`, then OpenCV | `video_parts/people.py:9` |

## Files

| File | Shape | Kept at |
|---|---|---|
| `<project>/style.json` | `series`, `project`, `library`, `heuristics`, `look`, `pace`, `camera`, `mix`, `voice`; all keys optional | `style.py:1`, `video.py:49` |
| `<project>/titles.json` | `{"<num>": "title"}`, title ≤ 120 characters | `ops.py:167` |
| `Episode N - Title/episode.py` | the script, timeline and pictures of one episode | `build_series.py:108` |
| `…/edl.json` | `fps, duration, voice, dissolve, fade, beats, events, broll, moves` | `video_parts/edl.py:5` |
| `…/episode.edl`, `…/<episode>.edl` | CMX 3600 plus the edit block | `edl_file.py:34`, `:107` |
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

The payload is `{"format": "apk-video-edit", "version": 1, "episode", "num", "edits"}` (`edl_file.py:30`). The twin reader is `js/edlFile.js` in EDITORS.Video. A change here needs the same change there.

## Standards

- CMX 3600 edit decision list, non-drop frame (`video_parts/edl.py:34`).

## Op result shapes (`ops.py`)

| Op | Result | Kept at |
|---|---|---|
| `episodes` item | `{num, dir, title, edl, edits, edl_delta, video, video_time, edl_time}`; the small list has `planned` in place of the three documents | `ops.py:60` |
| `job_state` | `{running, what, log, code}`; `log` is the last 6000 characters | `ops.py:130` |
| `queue_state` | `{ep, progress, shots, secs, order, pending: {num: seconds}, last: {num: {code, at, secs}}}`; `code` is an exit code or `stopped` | `ops.py:340` |
| `ls` | `{path, dirs, files}`, plus `{offset, total}` with a `limit`; names that start with `.` or `_` are left out | `ops.py:149` |
| `suggest` | `{ok, pictures: [{p, t, y, m, n, score, why, used}]}`, default 18 | `ops.py:526` |
| `preview` | `{ok, video}`; the job file is `video/preview/job.json` `{ep, shots, out}` | `ops.py:188` |
| `save_edits`, `saved` | `{ok, queued, planning}`, plus `later` when saved for later | `ops.py:382`, `:403` |
| `run` | `{ok, what}` (plan) or `{ok, queued, what}` (render); 409 `video_editor_busy` | `ops.py:427` |

Problem codes: `bad_input`, `video_editor_not_found` (404), `video_editor_busy` (409), `video_editor_render_failed` (500), `video_editor_edl_invalid` (`ops.py:40`, `edl_file.py:27`). The render queue waits `SETTLE` = 20 s after the last save (`ops.py:248`).

## Module hooks

- `ops.start()`, `ops.stop()`, and `ops.BG['on_finish']` callbacks `(num, code)` (`ops.py:249`, `:445`).
- `voice_bus.speak(text, voice, length_scale, sentence_silence, out, rate, ask, fetch)` and `ask(job, timeout, client_factory)` (`voice_bus.py:40`, `:82`).
- `video.py` runs the files of `video_parts/` in its own namespace, and `build_series.py` those of `series_parts/`; every name stays `video.<name>` (`video.py:93`, `build_series.py:221`).

## Episode file (`Episode …/episode.py`)

The build runs it as Python (`build_series.py:108`).

| Name | Shape |
|---|---|
| `EPISODE` | `{num, title, span: (from, to), runtime, logline, timeline: [(year, event, media)], beats: [(title, voice_over, [(picture, caption)])]}` |
| `PULLS` | `{beat title prefix: [folder, or (folder, file-name regex)]}` |
| `FILL` | folders that top up the beats |
| `CIRCUITS` | `[{code, title, narration, sources, pictures, cut, after}]` (`build_series.py:131`) |
| `STYLE` | overrides merged into `style.json` |

## style.json keys

| Section | Keys | Kept at |
|---|---|---|
| `series` | `title, subtitle, author, sites, video_prefix, closing_sub, footer, overview_name` | `build_series.py:41` |
| `project` | `mount`, `strip_prefixes` | `paths.py:31` |
| `library` | `drawings_db` (SQLite tables `title_blocks`, `files`), `people` | `series_parts/pictures.py:93`, `:326` |
| `heuristics` | `year_epoch, product_folders, code_variant, score, doc_name, not_photo_name, page_name, generic_names_extra, private, drawn, caption_skip_extra, code_folder, drawing, console, not_names_extra, stop_caps_extra, suggest_stop_extra` | `build_series.py:52`, `series_parts/pictures.py:8`, `video_parts/plan.py:29`, `ops.py:480` |
| `look` | `paper, ink, accent, font, font_regular, title_size, caption_size, card_darken, panel_ground` | `video.py:52` |
| `pace` | `fade, dissolve, min_shot, card, lead, tail`, and `words_per_minute, target_minutes, shot` (required by the build) | `video.py:56`, `build_series.py:166` |
| `camera` | `pan_rate, zoom_rate, max_span, people_rate, zoom_max, zoom_min` | `video.py:63` |
| `voice` | `length_scale, sentence_silence, narrator, reader` | `video.py:62` |
| `mix` | shares of `photo, product, schematic, drawing, page` | `style.py:32`, `series_parts/pictures.py:277` |

## edits.json

`{beats: {title: {text}}, shots: {id: {...}}, add: [...], order: {title: [ids]}, recent: [ids]}` (`series_parts/slides.py:97`, `video_parts/episode.py:54`). A shot takes `drop, src, srcs, under, caption, keys, ease, hold, cue, turn, effect, transition, beat, layout, title, top, sub`. A shot id is `card:<title>`, `<kind>:<paths joined by " | ">`, or the picture path (`video_parts/plan.py:153`).

A keyframe is `[t, u, v, m]` with an optional fifth value in degrees (`video_parts/shots.py:21`). `ease` is `smooth`, `linear`, `in` or `out`. `transition` is `fade, fadeblack, wipeleft, slideleft, cut` (`video_parts/episode.py:7`). `layout` is `side, stack, half, grid`.

## edl.json and other build files

| Item | Fields | Kept at |
|---|---|---|
| `edl.json` event | `n, id, beat, kind (card, pic, xfade, triple), src, srcs, under, trace, shot, rendered, lift, move, keys, dur, start` and the card, cue and frame fields | `video_parts/edl.py:9` |
| `edl.json` beat | `n, title, text, start, dur, voice, lead, words: [{w, t}]` | `video_parts/plan.py:285` |
| `edl.json` broll | `id, beat, start, dur, srcs, layout, caption, shot, rendered` | `video_parts/edl.py:23` |
| `video/render_state.json` | `{order, done, jobs, at, steps: [{id, kind, n, label, status}], current, next, total, done_count}` | `video_parts/episode.py:76` |
| `video/cache/boxes.json` | per picture: `view, thumb, pic, ink, faces, figure, figure_v` | `video_parts/plan.py:164` |
| `video/shots/NNN-<hash>.mp4`, `video/voice.wav`, `video/picture.mp4`, `<episode>.mp4`, `Videos/<prefix> - <episode>.mp4` | render output | `video_parts/plan.py:317`, `build_series.py:269` |
| `vo/NN - title.txt`, `vo/recorded/NN.wav`, `vo/tts/*.wav` | narration text, your recording, cached voice | `video_parts/voice.py:81`, `video_parts/plan.py:203` |
| `script.md`, `script.html`, `shot_list.csv`, `media/` | per episode; CSV columns `slide, beat, kind, caption, media_file, archive_file, layer_lift` | `series_parts/pages.py:126` |
| `index.html`, `<overview>.md`, `<overview>.html` | series overview | `series_parts/pages.py:159` |
| `APK_VIDEO_STATE/editor_data.js`, `.picture_looks.json`, `logs/editor_job.log`, `logs/render_bg.log` | state | `ops.py:99`, `series_parts/pictures.py:47`, `ops.py:35`, `:250` |

## Library files the engine reads

| File | Use | Kept at |
|---|---|---|
| `_catalog/catalog.json` | `files[]` with `p, k, t, y, m, mn, n, o, cat, x` for suggestions | `ops.py:505` |
| `_catalog/catalog.js` | `name = {files: [...]}` for cue names | `video_parts/plan.py:64` |
| `_catalog/rotation.js`, `timelines/data/rotation_overrides.json` | degrees counter-clockwise per path | `video_parts/pictures.py:7` |
| `_catalog/traces/*.json`, `_traces/<id>.svg` | traced line work (`data-rotate="0"`, `class="cl-…"`) | `series_parts/pictures.py:370`, `video_parts/pictures.py:148` |

## External programs

`ffmpeg`, ImageMagick (`convert`, `identify`), `pdftoppm`, Piper (`-m, -f, --sentence_silence, --length_scale`, `video_parts/voice.py:110`), OpenCV cascades `haarcascade_{frontalface_default,frontalface_alt2,eye}.xml`. Frame 1920x1080 at 30 frames a second; H.264 `yuv420p`, AAC (`video.py:19`, `video_parts/episode.py:104`).

## Editor page (`script-editor.html`)

`window.EDITOR_DATA`, the `/api/*` routes above, and `localStorage` keys `wbs-ed-*` (`script-editor.js`). Without a server, Save downloads `edits.json` (`script-editor-saving.js`). It links to `../viewer.html`, `../YOU_TUBE/index.html` and other library pages (`script-editor.html`).

## Audit coverage

Read in full: `editor.py`, `ops.py`, `edl_file.py`, `edl_history.py`, `paths.py`, `voice_bus.py`, `video.py`, `style.py`, `video_parts/*.py`, `build_series.py`, `series_parts/*.py`, `.gitignore`, `script-editor.html`.

Read in part: `script-editor{,-inspector,-saving,-timeline,-viewer,-wiring}.js`, as the lines that differ from their twins `js/editor*.js` in EDITORS.Video, which were read in full. The lines that are the same as the twin were not read a second time.

Not read: `script-editor.css`; the generated pages under `Documentation/`.
