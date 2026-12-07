# КАДР AI — HR Intelligence Platform

Статический frontend-прототип для GitHub Pages. В текущей версии используются демонстрационные данные и имитация ответов ассистента. Реальная LLM и корпоративная БД пока не подключены.

## Быстрый запуск на GitHub Pages
1. Создайте публичный репозиторий `kadr-ai` на GitHub.
2. Загрузите `index.html` в корень репозитория.
3. Откройте **Settings → Pages**.
4. В **Build and deployment** выберите **Deploy from a branch**.
5. Выберите ветку `main`, папку `/ (root)` и нажмите **Save**.
6. Через 1–3 минуты сайт появится по адресу `https://ВАШ-ЛОГИН.github.io/kadr-ai/`.

## Локальный просмотр
Можно просто открыть `index.html` в браузере — сборка и npm не нужны.

## Следующий этап
Подключить FastAPI backend, PostgreSQL и LLM API. Не храните API-ключи в frontend/GitHub Pages.
