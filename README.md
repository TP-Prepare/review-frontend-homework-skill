# review-homework

Скилл для менторов Технопарка VK, которые проверяют домашки по фронтенду в `frontend-park-mail-ru/homework_*`

Проверяет код и тесты, учитывает прошлые обсуждения в PR и готовит черновик ревью\
Публикует ревью только после подтверждения ментора

## Установка

Для работы нужен `gh` с авторизацией и правами назначать исполнителей и менять метки в репозитории курса\
Если есть право `push`, скилл сам одобрит заблокированный запуск CI

**Claude Code**

```text
/plugin marketplace add TP-Prepare/review-frontend-homework-skill
/plugin install review-homework@tp-prepare
```

**Codex**

```text
$skill-installer https://github.com/TP-Prepare/review-frontend-homework-skill/tree/main/skills/review-homework
```

**OMP**

```text
/marketplace add TP-Prepare/review-frontend-homework-skill
/marketplace install review-homework@tp-prepare
```

## Пример запроса

> отревьюй PR 4 в homework_2026_2
