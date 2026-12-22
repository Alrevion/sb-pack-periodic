# sb-pack-periodic

Declarative distillation rules for periodic notes. Events are sharded by day and month;
weekly and monthly syntheses are separate `synthesis` drafts and never `verified` atoms.

- Daily: group `event` atoms by ISO date and preserve source links.
- Weekly: synthesize the previous ISO week, including open commitments and overdue items.
- Monthly: synthesize the previous calendar month by domain and event type.
- Write new synthesis drafts to `staging/` for review; do not write directly to `memory/`.
