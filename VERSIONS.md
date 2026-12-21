# Transform Funding redesign: versions

| Version | What it is | Where |
|---|---|---|
| v3 (current) | Simplified, quote-focused page: one "Get a Quote" action, quick-estimate calculator in the hero, full deal calculator feeding a quote form, 4 programs, 3-step process, short FAQ | `/` (index.html) |
| v2 | Component-library version with full calculator, 6 programs, comparison table (client edits applied) | `/v2/` and git tag `v2` |
| v1 | First concept mockup (navy and brass), not kept in this repo | n/a |

Quote form: set `FORM_ENDPOINT` at the top of the script in `index.html` to a form service or CRM URL. While it is empty the form runs in preview mode and sends nothing.
