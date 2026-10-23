# 🎫 Билетный радар — вики

Telegram-бот, который следит за билетными сайтами (**24afisha.by / bycard.by**,
**Ticketpro.by**, **BezKassira.by**) и присылает уведомление, как только билеты
на интересующее событие поступают в продажу.

## Страницы

- **[Как работает бот](Как-работает-бот)** — полное описание устройства:
  - расписание опроса (3–6 / 5–10 / 30–60 минут по времени суток);
  - как часто перечитывается уже найденное событие;
  - бюджеты запросов к сайтам;
  - когда и как приходит уведомление, защита от дублей;
  - источники и логика наличия билетов;
  - команды, мини-приложение, ежедневная сводка;
  - таблицы БД и сквозной пример «добавил → получил уведомление».

## Для разработчиков

- [`README.md`](https://github.com/rodewitsch/tickets-sniffer-bot#readme) — описание для пользователя.
- [`docs/SERVER_GUIDE.md`](https://github.com/rodewitsch/tickets-sniffer-bot/blob/main/docs/SERVER_GUIDE.md) — сервер, логи, БД.
- [`docs/DEPLOY_DROPLET.md`](https://github.com/rodewitsch/tickets-sniffer-bot/blob/main/docs/DEPLOY_DROPLET.md) — деплой на Droplet.
- [`AGENTS.md`](https://github.com/rodewitsch/tickets-sniffer-bot/blob/main/AGENTS.md) — правила разработки.
