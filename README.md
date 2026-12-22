# sb-pack-periodic

Daily, weekly, and monthly Markdown templates for grouping `event` atoms and preparing periodic summaries.

This pack does not schedule notes or publish summaries automatically. New `synthesis` drafts go to `staging/` for review.

## What gets installed

- `plugins/distillers/sb-pack-periodic/` — plugin manifest and periodic distillation rules;
- `templates/periodic/daily.md` — daily note;
- `templates/periodic/weekly.md` — ISO-week summary;
- `templates/periodic/monthly.md` — calendar-month summary.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-periodic /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-periodic /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Copy `daily.md` for a new daily note and fill in events and open commitments.
2. Ask an agent to prepare a weekly or monthly `synthesis` from the sources and save the draft in `staging/`.
3. Review the draft before moving it to `memory/`; the pack does not do this automatically.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Daily groups `event` atoms by ISO date and preserves source links.
- Weekly prepares a summary for the previous ISO week, including open and overdue commitments.
- Monthly prepares a summary for the previous calendar month by domain and event type.
- Write new `synthesis` drafts only to `staging/`; never create them as `verified` automatically.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
