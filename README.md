# Tire & Rubber

Personal essays come first, followed by weekly reports. The report archive retains data/stories.json for story-level references.

The English articles live in notes/ and the Chinese companions in zh/notes/. The generated _data/related_essays.json includes local and cross-listed articles. Reports retain their existing reports/ and zh/reports/ paths and publication checks.

## Publishing

Each essay has one host site and one bilingual pair. The publishing tool regenerates the topic indexes and the personal homepage index from approved public pages. Do not edit generated JSON by hand. English is the default reading language. Choose 中文 to switch to the corresponding Chinese page.

Review local changes before publishing. Deploy the affected topic sites before updating the personal homepage. Keep the current GitHub Pages base paths and language links.

## Local preview

Place all three repositories side by side. With Python 3.10 or later available, run the following command from this directory.

```powershell
.\tools\start_preview.ps1
```

The server previews all three sites on localhost. Use Ctrl+C to stop it.
