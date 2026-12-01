# All Shook Up — Line Learner script

The app automatically loads `content/script/script.txt` when it starts. It is formatted as speaker-labelled dialogue with Act, Scene and song markers, so the Script reader, character filters and line-practice screens can work without a manual upload.

## Source and transcription quality

- The source was a 139-page scanned script.
- The available OCR pass was processed into 426 speaker-labelled turns across both acts.
- The app includes the supplied 11-character cast. There is no default character.
- Chad's "Ed" disguise dialogue is assigned to Chad for practice.
- Lines spoken by "ALL" are assigned to every cast member.
- Song markers connect recognised musical sections to the soundtrack where a matching track exists.

**Important:** this is a best-effort OCR transcription, not a proofread or authoritative script. OCR has misread some words, names, punctuation and stage directions, and some multi-speaker passages were merged by the scan/OCR layout. Source page references are retained in `script-structured.json` in the working content pack. Check questionable lines against the licensed source before rehearsal.

## Files

- `script.txt` — app-ready, speaker-labelled OCR draft (loaded automatically).
- `cast.json` — supplied cast; `defaultCharacter` is null.
- `scene-index.md` — provisional scene/page map.
- `song-index.md` — provisional musical-number index.
