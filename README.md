![Lolzteam](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-bump-lolz.png)

# Темы Lolzteam в Telegram

Отправьте `/start`. В меню бота можно добавить тему в список, проверить сохранённые записи или запросить поднятие. Удаление записи из списка бота оставляет саму тему на площадке.

## Как работает расписание

Между автоматическими проверками бот ждёт **12 часов**. Это интервал проверок. Возможность поднятия зависит от правил площадки и прав аккаунта.

Для проверки конкретной темы сначала откройте список в Telegram и убедитесь, что в нём сохранена нужная запись.

## Запуск

Для работы нужны локальные настройки Telegram и Lolzteam в `config.py`. Держите их вне публичного репозитория.

```bash
python -m pip install -r req.txt
python bot.py
```

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-menyu-bota-4470.svg" alt="Меню бота" align="middle">](handlers.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-raspisanie-a75d.svg" alt="Расписание" align="middle">](utils.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-hranenie-spiska-f6c2.svg" alt="Хранение списка" align="middle">](database.py)
