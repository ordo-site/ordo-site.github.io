# Ordo в Telegram: контекст

Состояние на 2027-01-02.

- `tg.html`: вход в мини-апп (Menu Button бота указывает на него).
- `ordo-tg-app` (Supabase, verify_jwt=false): вход и привязка по initData, `/webhook` (приветствие, /start, /stop), `/setup` (webhook, описание, команды). Код функции хранится только в Supabase.
- `ordo-tg`: рассылка и привязка по коду (`/start <код>` пересылается сюда).
- Cron: `ordo-tg-today` (07:30 МСК, будни) включён, `ordo-tg-tomorrow` отключён.
- Секреты: webhook, cron, `TG_BOT_TOKEN` заданы.

## Осталось

1. Проверить /start и привязку аккаунта.
2. Напоминания в `ordo-tg` на «ты», кнопка открывает сайт в браузере, а не мини-апп.
