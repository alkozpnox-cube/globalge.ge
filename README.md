# GLOBALGE Astro

Статический сайт на Astro. Для локального запуска установите Node.js 22.23.4 или новее в ветке 22, затем выполните `npm ci` и `npm run dev`. Команда `npm run build` создаёт сайт в `dist/`.

## Выгрузка на сервер

GitHub Actions собирает сайт при пуше в `main` и `develop`, а также в pull request в `main`. После успешной сборки ветки `main` содержимое `dist/` выгружается на FTP-сервер. Ручной запуск доступен во вкладке Actions.

В Settings → Environments → production → Environment secrets добавьте:

| Секрет | Значение |
| --- | --- |
| `FTP_SERVER` | Хост FTP-сервера без `ftp://` |
| `FTP_USERNAME` | Имя пользователя FTP |
| `FTP_PASSWORD` | Пароль FTP |
| `FTP_SERVER_DIR` | Каталог сайта на FTP, например `/public_html/` |

В Variables можно задать `FTP_PORT` и `FTP_PROTOCOL`. По умолчанию используются `21` и `ftp`. Если сервер поддерживает защищённый FTP, задайте `FTP_PROTOCOL=ftps` и порт, указанный хостингом.

Для синхронизации используется файл состояния `.ftp-deploy-sync-state.json` в каталоге сервера. Не удаляйте его между выгрузками. Проверьте путь `FTP_SERVER_DIR` перед первым запуском.
