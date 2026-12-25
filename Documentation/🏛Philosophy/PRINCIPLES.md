# Principles — youtube-editor

← [Repo README](../../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | Each thing the editor can do is written once. The web server and the bus worker call it. | `ops.py:1` |
| 2 | An op takes plain values and returns a JSON-ready dict. It knows nothing about HTTP or MQTT. | `ops.py:3` |
| 3 | What is particular to one project is in its `style.json`. The code holds generic defaults. | `style.py:1`, `build_series.py:5` |
| 4 | The saved file is the source of the edit. An NLE can read it. | `edl_file.py:1` |
| 5 | A shot is cached by what it is made of. Only changed shots render again. | `video.py:77` (`key_of`) |
| 6 | The old version is kept before a new one is written. | `edl_history.py:1` |
| 7 | A path from the page resolves only inside the library or the project. | `ops.py:105` (`inside`) |
| 8 | Saved edits render on their own after they rest for 20 seconds. | `ops.py:248` |
