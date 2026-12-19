[English](README.md) | **Русский**

# Project Orchestrator

Оркестратор разделяет задачу Codex на независимые части, распределяет общий лимит между подагентами и проверяет итоговый результат. Простые задачи основной агент выполняет сам.

## Единый установщик

[Выберите один способ установки](https://github.com/joewebkid/codex-skills/blob/main/README.ru.md). Git, Codex CLI, Node.js 22.16+.

```sh
npx github:joewebkid/codex-skills install project-orchestrator --ru
npx github:joewebkid/codex-skills setup project-orchestrator --ru
```

Координация агентов. Для установки шести ролей выполните `setup project-orchestrator`.

## Установка

Понадобятся Git и Node.js с npx. Выберите один вариант. Если вы уже устанавливали навык вручную, сначала проверьте, видит ли его Codex, чтобы не создавать дубликат.

**Для текущего проекта** запустите команду в его корне. Навык появится в `.agents/skills/project-orchestrator/`.

```sh
npx skills add joewebkid/project-orchestrator -a codex
```

**Для всех проектов текущего пользователя** добавьте флаг `-g`. Навык появится в `~/.agents/skills/project-orchestrator/`.

```sh
npx skills add joewebkid/project-orchestrator -a codex -g
```

Для ручной установки скопируйте содержимое репозитория в выбранную папку. Откройте новую сессию Codex и проверьте, появился ли навык. [Skills CLI](https://github.com/vercel-labs/skills) копирует вместе с ним шесть шаблонов ролей. Нужные роли зарегистрируйте отдельно по [инструкции](references/local-setup.ru.md). Для делегирования среда должна поддерживать подагентов.

## Пример

> `$project-orchestrator` Поручи одному агенту проверить изменения, а второму оценить покрытие тестами. Объедини выводы без правок файлов.

## Документация

- [Локальная настройка и регистрация ролей](references/local-setup.ru.md)
- [Протокол поручения и распределение слотов](references/delegation.ru.md)
- [Шаблон для AGENTS.md](assets/AGENTS.fragment.ru.md)
- [Инструкции навыка на английском языке](SKILL.md)
