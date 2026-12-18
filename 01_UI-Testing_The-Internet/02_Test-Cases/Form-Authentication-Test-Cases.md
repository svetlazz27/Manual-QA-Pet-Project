# TC-01. Успешная авторизация с валидными учетными данными

**ID:** 02TCA

**Предусловия:**
- Открыта главная страница сайта The Internet.
- Пользователь не авторизован.

**Тестовые данные:**
- Username: `tomsmith`
- Password: `SuperSecretPassword!`

**Шаги воспроизведения:**
1. Открыть страницу https://the-internet.herokuapp.com/.
2. Перейти по ссылке **Form Authentication**.
3. Ввести `tomsmith` в поле **Username**.
4. Ввести `SuperSecretPassword!` в поле **Password**.
5. Нажать кнопку **Login**.

**Ожидаемый результат:**
- Пользователь успешно авторизован.
- Открывается страница Secure Area.
- Отображается сообщение `You logged into a secure area!`.
- Доступна кнопка **Logout**.

**Окружение:**
- ОС: macOS 15.7.9.
- Браузер: Yandex Browser 26.11.0.2022 (64-bit).