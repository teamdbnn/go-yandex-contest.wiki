Документация: [yandex.ru/dev/id/doc/ru/how-to]( https://yandex.ru/dev/id/doc/ru/how-to)

## 1. Создание приложения
[oauth.yandex.ru/client/new](https://oauth.yandex.ru/client/new/)

### Название вашего сервиса
Любое

### Платформы приложения
Ставим галочку Веб-сервисы

Redirect URI: `https://oauth.yandex.ru/verification_code`

### Доступ к данным
`login:email`
`login:info`

### Почта для связи
Можно указать любую свою почту

После создания приложения можно будет получить свой `ClientID`

## 2. Получение ключа

Перейти в браузере по адресу ```https://oauth.yandex.ru/authorize?response_type=token&client_id=<YOUR ClientID>&login_hint=<Yandex email на который добавляется токен (не обязательно)>```

После успешной авторизации отобразится необходимый токен.

Адрес будет выглядеть следующим образом: `oauth.yandex.ru/verification_code#access_token=<AccessToken>&token_type=bearer&expires_in=31534143`