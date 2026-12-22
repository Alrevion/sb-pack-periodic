# sb-pack-periodic

Daily, weekly, and monthly Markdown templates for grouping `event` atoms and preparing periodic summaries.

## Rules

- Daily groups `event` atoms by ISO date and preserves source links.
- Weekly prepares a summary for the previous ISO week, including open and overdue commitments.
- Monthly prepares a summary for the previous calendar month by domain and event type.
- Write new `synthesis` drafts only to `staging/`; never create them as `verified` automatically.

## Files

- `plugins/distillers/sb-pack-periodic/` — plugin manifest and periodic distillation rules;
- `templates/periodic/daily.md` — daily note;
- `templates/periodic/weekly.md` — ISO-week summary;
- `templates/periodic/monthly.md` — calendar-month summary.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
