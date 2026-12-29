# Станислав · Junior Go Backend Developer

Разрабатываю сервисы на Go с PostgreSQL и Redis. В проектах разбираюсь, как восстанавливать фоновые задачи после сбоя и сохранять данные при одновременных правках.

Ищу удалённую или гибридную работу · UTC+3 · [Telegram @eclipsevlr](https://t.me/eclipsevlr)

## Основные проекты

### [DocMind](https://github.com/eclipse-vlr/docmind) · [Открыть демо](https://eclipse-vlr.github.io/docmind/)

Сервис отвечает на вопросы по PDF, DOCX, Markdown и TXT. В полной версии есть OCR для сканов PDF и раздельные библиотеки пользователей. Сервер ищет фрагменты через pgvector и проверяет, что модель ссылается только на найденные фрагменты.

В демо нажмите «Найти ответ», затем «Открыть в документе». Поиск по словам работает на двух примерах прямо в браузере, без вызова модели.

### [LinkForge](https://github.com/eclipse-vlr/linkforge)

Сервис сокращает ссылки и считает переходы. Для чтения из Redis задан отдельный тайм-аут. Если кеш не ответил вовремя, сервис запрашивает адрес в PostgreSQL.

[Пример запроса](https://github.com/eclipse-vlr/linkforge#пример) · [Тесты кеша](https://github.com/eclipse-vlr/linkforge/blob/master/internal/httpapi/cached_repository_test.go#L46) · [Готовые сборки](https://github.com/eclipse-vlr/linkforge/releases/latest)

### [SupportFlow](https://github.com/eclipse-vlr/SupportFlow)

Приложение подбирает статьи базы знаний и готовит черновик ответа для оператора поддержки. При сохранении сервер сверяет версию черновика, чтобы старая вкладка не затёрла свежие правки.

[Интерфейс и локальное демо](https://github.com/eclipse-vlr/SupportFlow#supportflow) · [Тест одновременных правок](https://github.com/eclipse-vlr/SupportFlow/blob/master/internal/store/history_test.go#L98)

## Ещё проекты

- [TaskFlow](https://github.com/eclipse-vlr/taskflow) — учебная очередь на Go и PostgreSQL. После сбоя задача может выполниться повторно, а записать результат может только текущий исполнитель.
- [TriggerLab](https://github.com/eclipse-vlr/TriggerLab) — приложение на C++20 и Win32 для тренировок в Kovaak’s и Aimlabs. Выполняет клик при наведении на выбранный цвет.

**Стек и проверки** · HTTP/REST, SQL, pgx, Docker, GitHub Actions, интеграционные тесты и `go test -race`.
