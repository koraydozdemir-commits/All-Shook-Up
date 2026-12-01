# All Shook Up — Line Learner script

The app automatically loads `content/script/script.txt` at startup. It is formatted as speaker-labelled dialogue with Act, Scene and song markers, so the Script reader, character filters and line-practice screens work without a manual upload.

## Source and transcription quality

- The source was a 139-page scanned script.
- The OCR pass has been organised into 426 speaker-labelled dialogue turns across both acts.
- The current draft includes 14 detected/anchored scene headings and 20 musical-section markers.
- The supplied 11-character cast is retained. There is no default character.
- Chad's "Ed" disguise dialogue is assigned to Chad for practice.
- Lines spoken by "ALL" are assigned to every cast member.
- Song markers connect recognised musical sections to the soundtrack where a matching track exists.

**Important:** this is a best-effort OCR transcription, not a proofread or authoritative script. OCR has misread some words, names, punctuation and stage directions, and some multi-speaker passages were merged by the scan/OCR layout. Use the source page references in `script-structured.json` to locate questionable passages, and check them against the licensed source before rehearsal.

## Files

- `script.txt` — app-ready, speaker-labelled OCR draft (loaded automatically).
- `script-structured.json` — structured dialogue turns with speaker, act, scene, song and source-page metadata.
- `all-shook-up-ocr-transcript.txt` — complete OCR pass, preserving all 139 page boundaries.
- `cast.json` — supplied cast; `defaultCharacter` is null.
- `scene-index.md` — provisional scene/page map.
- `song-index.md` — provisional musical-number index.
