# Learn Everything: daily content

Content files for the [Learn Everything](https://github.com/alexkhwa/learn-everything) app. This repository holds generated content only, no code. It is public so the app can download from it.

## Layout
- `manifest.json`: the index the app reads first. Lists every published day (newest is `latest`) with paths to its files, relative to the manifest.
- `days/YYYY-MM-DD/`: one folder per day, with `world-today.json`, `daily-learn.json` and any images the lesson uses.
- `topics.json`: the master Daily Learn topic catalogue. Each topic's `used` flag is set to `true` when it becomes a lesson, so topics don't repeat until all have been used.

The formats are defined by the JSON Schemas in the app repository (`schemas/`). Check a change before publishing, from the app repository:

```bash
node tools/validate.mjs ../learn-everything-content-public
```

## How it's updated
A Claude scheduled task writes each new day shortly after midnight Paris time and adds it to `manifest.json`. Edits by hand are fine too, as long as validation passes.

The app downloads from `https://raw.githubusercontent.com/alexkhwa/learn-everything-content-public/main/`.
