# sb-pack-periodic

Содержит ежедневные, еженедельные и месячные Markdown-шаблоны для группировки событий `event` и подготовки периодических сводок.

Пак не планирует заметки по расписанию и не публикует сводки автоматически. Черновики `synthesis` сначала попадают в `staging/` для проверки.

## Что установится

- `plugins/distillers/sb-pack-periodic/` — манифест и правила периодической дистилляции;
- `templates/periodic/daily.md` — заметка за день;
- `templates/periodic/weekly.md` — сводка за ISO-неделю;
- `templates/periodic/monthly.md` — сводка за календарный месяц.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-periodic /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-periodic /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Скопируйте `daily.md` для новой ежедневной заметки и заполните события и открытые обязательства.
2. Для еженедельной или месячной сводки попросите агента собрать `synthesis` по источникам и сохранить черновик в `staging/`.
3. Проверьте черновик перед переносом в `memory/`; пак не делает это автоматически.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Daily группирует `event` по ISO-дате и сохраняет ссылки на источники.
- Weekly готовит сводку за предыдущую ISO-неделю, включая открытые и просроченные обязательства.
- Monthly готовит сводку за предыдущий календарный месяц по доменам и типам событий.
- Новые `synthesis` пишите только в `staging/`; не создавайте их как `verified` автоматически.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
