Документация: [yandex.ru/dev/id/doc/ru/how-to](https://yandex.ru/dev/id/doc/ru/how-to)

## Создание приложения
1. Перейти по адресу: [oauth.yandex.ru/client/new](https://oauth.yandex.ru/client/new/)

1. Название вашего сервиса
Любое (к примеру contest-api)

![image](https://github.com/teamdbnn/go-yandex-contest/assets/2788396/c151b79d-ca10-49ea-87aa-52fd34967b51)

3. Платформы приложения
Ставим галочку Веб-сервисы

Необходимо установить Redirect URI `https://oauth.yandex.ru/verification_code`

![image](https://github.com/teamdbnn/go-yandex-contest/assets/2788396/702cc7e4-ee93-4cfd-a871-bc76f0d2c8a6)


3. Доступ к данным.
Выбрать из списка

`contest:submit`
`contest:manage`

![image](https://github.com/teamdbnn/go-yandex-contest/assets/2788396/a3dc25ab-3ef8-4966-b862-5ce5ac4d714d)

После создания приложения можно будет получить свой `ClientID`

![image](https://github.com/teamdbnn/go-yandex-contest/assets/2788396/5126420a-7dff-4b90-b2e0-b1c8d50ec3bd)

## Получение ключа

Перейти в браузере по адресу ```https://oauth.yandex.ru/authorize?response_type=token&client_id=<YOUR ClientID>```

После успешной авторизации отобразится необходимый токен.

![image](https://github.com/teamdbnn/go-yandex-contest/assets/2788396/578cfdeb-3462-4cef-a4f0-cae80f5cf389)
