# Ordo в Telegram: контекст

Состояние на 2027-01-01.

- `ordo-tg` (Supabase): привязка по коду, /stop, рассылка. Развёрнута.
- `ordo-tg-app` (Supabase): вход и привязка по initData. Развёрнута, verify_jwt=false.
- `tg.html` (ветка `telegram-miniapp`): вход в мини-апп.
- Cron: `ordo-tg-today` (07:30 МСК, будни) включён, `ordo-tg-tomorrow` отключён.
- Секреты: webhook и cron заданы; `TG_BOT_TOKEN` и `TG_BOT_USERNAME` не заданы.

## Осталось

1. Добавить секрет `TG_BOT_TOKEN`.
2. Влить ветку в основную.
3. В @BotFather задать Menu Button: https://ordo-site.github.io/tg.html
4. Проверить webhook (нужен для /stop).
5. Ответ `ordo-tg` на /start <код> всё ещё упоминает вечернее напоминание.
