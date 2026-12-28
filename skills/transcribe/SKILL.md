---
name: Transcribe Video/Audio
description: Transcribes video or audio files into subtitles (.srt) using the babelscribe tool, ensuring maximum accuracy.
---

## When to use

Turn a media file (video or audio) into subtitles. This wraps the `babelscribe` MCP tools, which are called through Code Mode (`execute` → `tools.babelscribe.*`), not a CLI.

## Workflow

1. Resolve an **absolute** path to the media file. `file_path` must be absolute; a bare name like `KSP.mp4` fails. Use `find_media` if you only know part of the filename.
2. Choose the options that matter for the content:
   - `language`: pass the real code (e.g. `"pt"` for Brazilian Portuguese) instead of trusting `"auto"` — more reliable.
   - `vocabulary`: comma-separated proper nouns and technical terms (game/character/place names, jargon). The biggest lever against misheard names; supply everything you know about the video. If a `glossary.md` exists in the working directory, read it and include its terms.
   - `accurate`: `true` for maximum accuracy (slower). First run downloads a ~1.6 GB model; the first accurate run in Thai/Hindi also downloads a fine-tune.
   - `speakers`: `true` to label who speaks when (interviews, meetings, podcasts).
   - `formats`: defaults to `srt,txt,json`; add `ass` for styled subtitles.
3. Call it:

   ```js
   return await tools.babelscribe.transcribe({
     file_path: "E:\\02_VideosFinais\\KSP.mp4",
     language: "pt",
     vocabulary: "Kerbal Space Program, Kerbin, navinha",
     accurate: true,
   });
   ```

4. Outputs land **next to the media file**: `<name>.srt`, `<name>.txt`, `<name>.json` (word timings). Pass `output_dir` to redirect them.

## Correcting a transcript

Do not hand-edit the `.srt`. The source of truth is the `.json`:

1. Edit the `text` field of the entries you want to change in `<name>.json`.
2. If the `.srt` shows words split mid-word across lines/cues (e.g. `na \n quele`) or lone punctuation cues (`.`, `,`), the `words` array has subword fragments: merge every token that does not start with a space into the previous token (keep the first start, last end), and attach punctuation-only tokens to the previous word. Then the writer can only split at real word boundaries.
3. Call `convert_subtitles({ json_path: "<name>.json" })` to regenerate `.srt`/`.txt` from the edited JSON, keeping the original timing.

For a full proofread, hand the transcript to the `reviewer` subagent. It reads the `.srt` in bounded chunks (never the whole file at once, never the big word-timing `.json`), records suggestions in `<basename>.review.md` next to the transcript, and returns them for you to apply through this JSON → `convert_subtitles` loop. For long files you can scope it to a cue range per call.

## Glossary

Keep `<workdir>/glossary.md`: one term per line, with a short note where useful (channel names, game items, translated jargon that looks like an error). Feed it to `vocabulary` at transcription time, hand it to the `reviewer` as context, and add an entry every time a correction is confirmed, so the same non-errors are not re-flagged.

## Notes

- The `babelscribe` server description is injected into the prompt automatically; this skill adds the workflow, not a re-documentation of the tool.
- A stopped model download resumes on the next call.