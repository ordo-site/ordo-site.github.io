# Ordo в Telegram: контекст

Состояние на 2027-01-01.

- `ordo-tg` (Supabase): привязка по коду, /stop, рассылка. Уже развёрнута.
- `tg.html` (ветка `telegram-miniapp`): вход в мини-апп.
- `ordo-tg-app`: вход и привязка по initData. ЕЩЁ НЕ РАЗВЁРНУТА.
- Cron: `ordo-tg-today` (07:30 МСК, будни) включён, `ordo-tg-tomorrow` отключён.
- Секреты: webhook и cron заданы, `TG_BOT_USERNAME` не задан, `TG_BOT_TOKEN` не проверен.

## Осталось

1. Развернуть `ordo-tg-app` (verify_jwt=false).
2. Проверить `TG_BOT_TOKEN`.
3. Влить ветку в основную.
4. В @BotFather задать Menu Button: https://ordo-site.github.io/tg.html
5. Ответ бота в `ordo-tg` на /start <код> всё ещё упоминает вечернее напоминание.
