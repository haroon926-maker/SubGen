# Subtitle module update notes

## Included in this update
- Reduced the subtitle editor height so the screen is not dominated by a large text box.
- Renamed the YouTube action to accurately describe its current behavior: it loads captions already exposed by the remote service.
- Added an explanation in the app that this action does not create new subtitles from video audio.
- Tightened YouTube URL validation and reduced network timeouts; remote HTTP errors now show a short user-facing message.
- Updated the footer so it does not imply that third-party services are unlimited or guaranteed.

## Important limitations (not falsely advertised as complete)
- This project still does **not** contain an offline speech-to-text model or runtime. Therefore it cannot yet generate subtitles from arbitrary video/audio locally.
- This project still uses a third-party online endpoint for existing YouTube captions and MyMemory for translation. Those services can impose limits or become unavailable. They are not a guaranteed unlimited offline solution.
- Offline translation also requires shipping compatible translation models, which are not included in this archive.
- A reliable fully offline implementation needs model/runtime integration (for example, an on-device Whisper-compatible runtime plus separately licensed translation models), model download/storage UI, device-memory checks, and testing on target phones.

No API key, paid API integration, or credit billing code has been added by this update.
