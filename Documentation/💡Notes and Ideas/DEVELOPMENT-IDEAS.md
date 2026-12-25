# Development ideas — youtube-editor

← [Repo README](../../README.md)

These are directions that the code and its history show. Roadmap items are only in the APK.audio `roadmap.htm`.

- **From one series to any series.** The tool began as `YOU_TUBE/tools` for one series. Its particulars then moved into `style.json`, and the Ward-Beck build stayed byte-identical (README).
- **One core, two doors.** `ops.py` lets a local web page and a bus worker share one behaviour (ROAD-3452).
- **The edit travels as an interchange file.** CMX 3600 is read by editing programs. The extra data rides in comment lines that they skip.
- **The voice can live elsewhere.** A voice from Piper here and from voice_synth has the same cache name. A beat is not voiced two times (`video_parts/voice.py:81`).
- **Smaller files.** The large page and build scripts were split into stage files (ROAD-3767).
