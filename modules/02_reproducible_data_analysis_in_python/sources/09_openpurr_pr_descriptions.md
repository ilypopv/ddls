# Источники: openpurr + AI-генерация названий/описаний PRов

> Урок 2 — Reproducible Data Analysis in Python. Только проверенные URL (webfetch OK, 09.10.2026).

## 1. openpurr — README (основной инструмент урока)

- **URL:** https://github.com/ilypopv/openpurr
- **Тип:** README open-source CLI-утилиты (MIT, PyPI `openpurr`, команда `opo`)
- **Выжимка:**
  - Что делает: CLI генерирует PR title + description и post-review summary из `git diff` против base-ветки с помощью LLM.
  - Установка: `uv tool install openpurr` (рекомендовано) или `pipx install openpurr`; требования Python 3.11+, `git` на PATH.
  - Ключевые команды: `opo` (diff против `main`), `opo --base develop`, `opo review` / `opo review --commits 3` (саммари изменений после ревью), `opo setup`, `opo config describe/get/set`, `opo models`.
  - Провайдеры: Ollama (default, local-first), OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, llama.cpp, MLX; конфиг `~/.openpurr` в формате `OPO_KEY=value` (`OPO_PROVIDER`, `OPO_MODEL`, `OPO_API_KEY`, `OPO_HOST`, `OPO_TEMPERATURE=0.0`, `OPO_BASE=main`, `OPO_LANGUAGE=en`).
  - Все PR в истории самого openpurr сгенерированы им самим (пример — PR #11 `feat(config): add support for custom system prompt overrides` со структурой Summary / Type of Change / Key Changes / How Has This Been Tested); кастомные промпты через секцию после `---`: `INIT PROMPT:` (для `opo`) и `REVIEW PROMPT:` (для `opo review`).
- **Что цитировать в уроке:** команды `opo` / `opo review`, пример вывода PR #11 как шаблон хорошего PR title/description, local-first связку Ollama + Gemma и cloud-альтернативу Gemini free tier.

## 2. GitHub Docs — Creating a pull request (официальная механика)

- **URL:** https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request
- **Тип:** официальная документация GitHub
- **Выжимка:**
  - PR открывается только между двумя разными ветками; base (куда) vs compare/head (откуда).
  - Web UI: выбрать ветку → `Compare & pull request` → заполнить title + description → `Create Pull Request` (или Draft).
  - CLI: `gh pr create`, флаги `--title` / `--body`, `--base` / `--head`, `--draft`, `--label`, `--reviewer`, `--assignee`, `--web`.
  - После открытия PR новые коммиты в head-ветке автоматически добавляются в PR; связь PR↔issue (`Fixes #N`) закрывает issue при мерже.
- **Что цитировать в уроке:** связку «openpurr генерирует `--title`/`--body` → вставляется в `gh pr create --title ... --body ...` или веб-форму»; различие base/head.

## 3. GitHub Docs — Best practices for pull requests (что такое «хороший» PR)

- **URL:** https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/best-practices-for-pull-requests
- **Тип:** официальная документация GitHub (best practices)
- **Выжимка:**
  - Маленькие сфокусированные PR: проще ревьюить, безопаснее мержить; большой чейндж — дробить на PR по одному назначению.
  - Title + description дают контекст: why (зачем), what (что изменилось), where смотреть в первую очередь и какой фидбек нужен.
  - Self-review перед запросом ревью: прочитать diff, убрать случайные изменения, проверить CI/тесты.
  - Copilot может сгенерировать summary PR, но автор обязан его проверить и добавить контекст, известный только ему (цель, важные файлы, риски, security-сигналы).
  - Связность: линки на issues/projects ключевыми словами (`Closes #N`), лейблы статуса (ready/blocked/WIP).
- **Что цитировать в уроке:** чеклист хорошего описания (why/what/риски/куда смотреть) как критерий оценки AI-сгенерированного текста от openpurr; правило «AI-черновик + обязательная ручная правка».

## 4. OpenCommit — аналог для контекста (AI commit messages, не PR)

- **URL:** https://github.com/di-sukharev/opencommit
- **Тип:** README популярного аналога (7.5k stars, победитель GitHub hackathon 2023, npm `opencommit`, команда `oco`)
- **Выжимка:**
  - Генерирует commit messages (не PR-описания): `git add <files> && oco`; конфиг `OCO_*` в `~/.opencommit` или `.env` (`OCO_AI_PROVIDER`, `OCO_MODEL`, `OCO_LANGUAGE`, `OCO_EMOJI`, `OCO_DESCRIPTION`).
  - Поддерживает те же провайдеры (OpenAI/Anthropic/Ollama/llama.cpp/Gemini и др.), `oco models`, `oco hook set` (git-хук `prepare-commit-msg`), GitHub Action для улучшения сообщений.
  - Промпт-модули: `conventional-commit` (default) или `@commitlint`; шаблон `OCO_MESSAGE_TEMPLATE_PLACEHOLDER` (`oco '#205: $msg'`).
- **Что цитировать в уроке:** место openpurr в экосистеме — OpenCommit закрывает уровень коммитов (`oco`), openpurr — уровень PR (`opo`); оба local-first через Ollama; оба используют Conventional Commits.

## 5. GitHub Copilot code review — облачный аналог (референс экосистемы)

- **URL:** https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review
- **Тип:** официальная документация GitHub Copilot
- **Выжимка:**
  - Copilot как ревьюер: `Request` под Reviewers, `gh pr create --reviewer @copilot` / `gh pr edit --add-reviewer @copilot`; severity High/Medium/Low + suggested changes в один клик.
  - Настройка через `.github/copilot-instructions.md`, `AGENTS.md`, path-specific `.github/instructions/**/*.instructions.md`.
  - Требует Copilot-план (платно), работает через GitHub Actions; auto-review и re-review на каждый push опциональны.
- **Что цитировать в уроке:** контраст с openpurr — Copilot облачный/платный и встроен в GitHub, openpurr бесплатный/offline (Ollama) и работает локально до создания PR; связка «opo пишет описание → Copilot/человек ревьюит».

---

### Как использовать в уроке 2 (черновик для автора)

- Блок «Зачем AI-описания PR»: источник 3 (чеклист хорошего PR: why/what/куда смотреть) + источник 2 (куда вставляется title/body).
- Блок «openpurr hands-on»: источник 1 — `uv tool install openpurr && opo setup && opo` → скопировать title/body в `gh pr create` → `opo review` после правок; пример PR #11 как эталон структуры.
- Блок «Экосистема»: источник 4 (OpenCommit = коммиты) vs источник 1 (openpurr = PR) vs источник 5 (Copilot = облачное ревью); вывод — local-first бесплатный стек для студентов.
- Упражнение-минимум: ветка → маленький дифф → `opo` → вручную дописать why + риски (по чеклисту источника 3) → создать PR → запросить ревью.
