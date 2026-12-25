# Architecture — youtube-editor

← [Repo README](../../README.md)

```text
script-editor.html ── /api/… ──▶ editor.py ──┐
                                             ├─▶ ops.py ─▶ build_series.py ─▶ video.py ─▶ ffmpeg
EDITORS.Video page ── MQTT ──▶ its worker ───┘        │
                                                      └─▶ render queue (one episode at a time)
```

| Part | Files | Job |
|---|---|---|
| Web server | `editor.py` | Serves the page, the project and the library on `127.0.0.1:8767`. |
| Operations | `ops.py` | Episodes, library, edits, queue, preview, picture suggestions. |
| Build | `build_series.py`, `series_parts/` | Script, pages, shot list, slides and your edits. |
| Render | `video.py`, `video_parts/` | pictures, shots, people, voice, plan, edl, episode. |
| Saved file | `edl_file.py`, `edl_history.py` | Edit block, history, changes. |
| Settings | `paths.py`, `style.py` | Where things are and how this project looks. |
| Voice | `voice_bus.py` | Asks voice_synth on the bus. |
| Page | `script-editor.html`, `.css`, six `script-editor*.js` | Timeline editor. |

## Data flow

1. `build_series.py` reads `style.json` and each `episode.py`, then applies the saved edits.
2. `plan_episode` voices each beat and cuts shots on the words that name the pictures.
3. `write_edl` writes `edl.json` and `episode.edl`.
4. `render_episode` renders changed shots in parallel, dissolves them and lays the voice under them.

## Picture suggestions

`ops.suggest` reads `<library>/_catalog/catalog.json`. It scores pictures by the rare words they share with the voice over the shot (`ops.py:526`).
