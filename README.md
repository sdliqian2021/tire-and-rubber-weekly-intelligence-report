# Tire & Rubber Intelligence

This public GitHub Pages repository contains Qian Li's author-controlled tire and rubber industry notes.

**Live site:** [sdliqian2021.github.io/tire-and-rubber-weekly-intelligence-report](https://sdliqian2021.github.io/tire-and-rubber-weekly-intelligence-report/)

The site intentionally uses a simple bilingual blog format:

- `zh/reports/` contains the Chinese-first weekly reports;
- `reports/` preserves the existing English weekly report paths;
- the homepage (`index.md`) opens in English and lists the English card of each report pair with an `English | 中文` link row; `zh/index.md` is the Chinese homepage at `/zh/`, reached through the language switch. Chinese remains the authoring language: every report is drafted and reviewed in Chinese first and the English page is derived from it. Both homepage files are author-controlled and outside the report sync;
- `data/stories.json` keeps one backward-compatible record per story, with optional Chinese display and route fields;
- accepted bilingual reports share stable story anchors, evidence dates, sources, and quantitative facts.

AI agents may help collect, organize, and check public information. The human author may edit any canonical post at any time and explicitly decides when its current version is copied here, committed, and published.

## Related technical thoughts

The home page gathers all tire-related technical thoughts — the author's own analysis, the most important part of this site — above the weekly report list. The list is driven by `_data/related_essays.json`; the essays themselves are published on the main blog. When a new tire-related essay is published there, add a matching entry here with `date`, `title_zh`, `url_zh`, `description_zh`, and the English companion's `title_en`, `url_en`, and `description_en`; every listed essay is a Chinese-first bilingual pair. The English homepage renders the `*_en` fields and the `/zh/` homepage renders the `*_zh` fields. URLs are root-relative main-site paths such as `/zh/posts/example.html`.

GitHub Pages deploys from the `main` branch and repository root. Drafts, private research records, credentials, source captures, and approval records do not belong in this repository.

## Preview both public sites locally before publishing

From PowerShell or Command Prompt in this repository, run:

```powershell
.\preview.cmd
```

The relative command works after the shell has been changed into this repository. Alternatively, double-click `preview.cmd` in File Explorer. The launcher finds an installed Python 3 even when `python` is not on PATH and, if port 4000 is occupied, selects the first available port through 4010.

The command opens the Technical Thoughts home page and also serves the Intelligence project:

```text
Technical Thoughts: http://127.0.0.1:4000/
Intelligence:       http://127.0.0.1:4000/tire-and-rubber-weekly-intelligence-report/
```

Keep the PowerShell window open. After changing a homepage, report, layout, or CSS file in either public repository, save it and refresh the browser. Navigation between the two sites remains local. Press `Ctrl+C` when finished. This preview does not commit, push, deploy, or modify the public story index.
