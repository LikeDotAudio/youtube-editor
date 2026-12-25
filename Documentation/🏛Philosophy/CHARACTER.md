# Character — youtube-editor

← [Repo README](../../README.md)

## What it cares about

It cares about old things shown with respect. The narrator says a year as a person says it. `say_year` turns 1905 into "nineteen oh five" (`video_parts/voice.py:21`). A drawing number such as 970922 is read in two parts, "ninety-seven, nine twenty-two" (`video_parts/voice.py:48`).

It cares about calm motion. The camera has a top speed: "6% of the picture a second across, zoom 0.08 a second" (`video.py:30`). Moves render at 200 frames a second and blend down to 30 (`video.py:21`).

## Its voice

- "A request the editor cannot do: status (as HTTP would say it), the message, and the problem code." (`ops.py:41`)
- "stopped by kill: still put the render back in the queue" (`editor.py:129`)
- "a listener never stops the queue" (`ops.py:294`)
- "a mix of topics: no more than three from one folder while others are left" (`ops.py`, `suggest`)

## Odd choices and their reasons

- `video.py` and `build_series.py` run their stage files with `exec` in one namespace. So a caller can set `video.RENDER_FPS` and every stage sees it (`video.py:88`). The split came from large-file work (ROAD-3767).
- The page was once named `spript editor.html`. The server still redirects that old name, for bookmarks (`editor.py:29`).
- `WBS_SERIES` and `WBS_ARCHIVE` are still read. The editor grew up as the tool of one series, and that layout still works (`paths.py:5`).
- A preview renders at 60 frames a second with less blur, to come back quickly (`ops.py:208`).
