# Ordo в Telegram: контекст

Состояние на 2027-01-01.

- `ordo-tg` (Supabase): привязка по коду, /stop, рассылка. Развёрнута.
- `ordo-tg-app` (Supabase): вход и привязка по initData. Развёрнута, verify_jwt=false.
- `tg.html` (ветка `main`): вход в мини-апп.
- Cron: `ordo-tg-today` (07:30 МСК, будни) включён, `ordo-tg-tomorrow` отключён.
- Секреты: webhook, cron и `TG_BOT_TOKEN` заданы; `TG_BOT_USERNAME` не задан.

## Осталось

1. В @BotFather задать Menu Button: https://ordo-site.github.io/tg.html
2. Проверить вход из Telegram.
3. Проверить webhook (нужен для /stop).
4. Ответ `ordo-tg` на /start <код> всё ещё упоминает вечернее напоминание.
