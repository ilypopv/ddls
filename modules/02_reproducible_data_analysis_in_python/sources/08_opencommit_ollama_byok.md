# Источники: OpenCommit + Ollama + BYOK (урок 2, блок Git / Conventional Commits)

Все URL ниже реально проверены через webfetch 09.10.2026. Редиректов, требовавших перехода, не было.

---

## 1. OpenCommit — основной репозиторий (README)

- **Название:** di-sukharev/opencommit — Auto-generate meaningful commits in a second
- **URL:** https://github.com/di-sukharev/opencommit
- **Тип:** Первоклассный источник — официальный репозиторий инструмента (MIT, ~7.5k stars, победитель GitHub 2023 hackathon)
- **Выжимка:**
  - Установка глобально: `npm install -g opencommit`; генерация коммита: `git add <files...> && oco` (`oco` сам делает `git add`, если забыли).
  - Ключ провайдера хранится локально в `~/.opencommit`: `oco config set OCO_API_KEY=<your_api_key>`.
  - По умолчанию промпт-модуль `conventional-commit` (`OCO_PROMPT_MODULE=conventional-commit`), есть режим `@commitlint` (`oco config set OCO_PROMPT_MODULE=@commitlint`, `oco commitlint force/get`, файл `.opencommit-commitlint`).
  - Поддерживаются GitMoji (`oco config set OCO_EMOJI=true/false`, флаг `oco --fgm` для полной спецификации), пропуск подтверждения (`oco --yes`), git-хук `oco hook set/unset` (prepare-commit-msg), GitHub Action, `.opencommitignore` (локальный + `~/.opencommitignore`, дефолт `*-lock.*`, `*.lock`).
  - Провайдеры из README: `openai (default), anthropic, azure, ollama, llamacpp, gemini, flowise, deepseek, aimlapi, openrouter, orcarouter`. Команды: `oco config describe` / `oco config describe OCO_MODEL`, `oco models`, `oco models --refresh`, `oco models --provider anthropic`.
- **Точные команды/ключи для цитирования:**
  - `npm install -g opencommit`
  - `oco config set OCO_API_KEY=<your_api_key>`
  - `git add <files...> && oco`
  - `oco config set OCO_PROMPT_MODULE=@commitlint` / `=conventional-commit`
  - `oco hook set` / `oco hook unset`
  - `OCO_AI_PROVIDER, OCO_MODEL (default gpt-4o-mini), OCO_LANGUAGE, OCO_EMOJI, OCO_DESCRIPTION, OCO_ONE_LINE_COMMIT, OCO_TOKENS_MAX_INPUT/MAX_OUTPUT, OCO_API_URL, OCO_GITPUSH, OCO_MESSAGE_TEMPLATE_PLACEHOLDER ($msg)`

## 2. OpenCommit + Ollama — локальный запуск (тот же README, раздел «Running locally with Ollama»)

- **Название:** OpenCommit README, раздел «Running locally with Ollama» (+ «Running locally with llama.cpp»)
- **URL:** https://github.com/di-sukharev/opencommit (якорь раздела — тот же документ)
- **Тип:** Первоклассный источник — официальная инструкция автора opencommit
- **Выжимка:**
  - Шаги: установить и запустить Ollama → один раз `ollama run mistral` (pull модели) → в проекте `oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='llama3:8b'` (дефолтная модель `mistral`).
  - Удалённый Ollama (docker/другая машина с GPU): `oco config set OCO_API_URL='http://192.168.1.10:11434/api/chat'` — дефолтный локальный эндпоинт `http://localhost:11434`.
  - Troubleshooting `connect ECONNREFUSED ::1:11434`: Ollama не слушает IPv6 — фикс `export OLLAMA_HOST=0.0.0.0` (добавить в `.bashrc`/`.zshrc`).
  - Альтернатива llama.cpp: `oco config set OCO_AI_PROVIDER='llamacpp' OCO_API_URL='http://localhost:8080'`; переключение провайдеров общим шаблоном `oco config set OCO_AI_PROVIDER=ollama OCO_API_KEY=<...> OCO_API_URL=<...>`.
- **Точные команды/ключи для цитирования:**
  - `oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='llama3:8b'`
  - `oco config set OCO_API_URL='http://192.168.1.10:11434/api/chat'`
  - `export OLLAMA_HOST=0.0.0.0`
  - `oco config set OCO_AI_PROVIDER='llamacpp' OCO_API_URL='http://localhost:8080'`

## 3. OpenCommit на npm — версия, установка, зависимости

- **Название:** opencommit — npm package page
- **URL:** https://www.npmjs.com/package/opencommit
- **Тип:** Реестр пакетов — подтверждение дистрибуции и актуальной версии
- **Выжимка:**
  - Актуальная версия на момент проверки: **3.3.10** (опубликована ~2 мес. назад), лицензия MIT, ~2 744 загрузок/нед.
  - Установка как в README: `npm install -g opencommit` / `npm i opencommit`; репозиторий и homepage указывают на https://github.com/di-sukharev/opencommit.
  - README на npm дублирует GitHub-версию (Ollama-раздел, провайдеры, `oco models`, прокси `OCO_PROXY`), т.е. цитировать можно любой из двух.
- **Точные команды для цитирования:** `npm install -g opencommit`, `npm i opencommit`

## 4. Ollama — официальный сайт

- **Название:** Ollama — build with open models (locally or in cloud, privacy-first)
- **URL:** https://ollama.com
- **Тип:** Первоклассный источник — официальный сайт вендора
- **Выжимка:**
  - Позиционирование: самый популярный способ запускать открытые модели локально или в облаке; промпты не хранятся и не идут в обучение.
  - Масштаб экосистемы (с главной): 9M+ установок/мес, 1B+ скачиваний моделей, 200T+ токенов.
  - Точки входа для урока: кнопки Download / Models / Docs — вести студентов на https://ollama.com/download и https://ollama.com/search.
- **Для цитирования:** слоган «Your prompts are never stored or trained on», ссылки Download / Models / Docs.

## 5. Ollama — репозиторий + REST API на localhost:11434

- **Название:** ollama/ollama — Get up and running with open models (182k stars)
- **URL:** https://github.com/ollama/ollama
- **Тип:** Первоклассный источник — официальный репозиторий движка
- **Выжимка:**
  - Установка: macOS/Linux `curl -fsSL https://ollama.com/install.sh | sh`, Windows `irm https://ollama.com/install.ps1 | iex`, Docker-образ `ollama/ollama`; библиотеки `ollama-python`, `ollama-js`.
  - REST API пример из README: `curl http://localhost:11434/api/chat -d '{"model": "gemma4", "messages": [{"role": "user", "content": "Why is the sky blue?"}], "stream": false}'`.
  - Бэкенд: llama.cpp (Georgi Gerganov); ссылки на CLI reference, REST API reference, Modelfile, импорт моделей.
- **Точные команды для цитирования:**
  - `curl -fsSL https://ollama.com/install.sh | sh`
  - `curl http://localhost:11434/api/chat -d '{...}'`

## 6. Ollama Docs — Quickstart (pull / run / local vs cloud)

- **Название:** Ollama Docs — Quickstart
- **URL:** https://docs.ollama.com/quickstart
- **Тип:** Первоклассный источник — официальная документация
- **Выжимка:**
  - Старт: скачать Ollama, `ollama` → мастер настройки; локальная модель без API-ключа: `ollama pull gemma4:e2b`, затем запрос на `http://localhost:11434/api/chat`; интерактивный чат: `ollama run gemma4:e2b` (выход `/bye`).
  - На Linux, если сервер не запущен: `ollama serve`. Облачные модели — только с `OLLAMA_API_KEY` (`export OLLAMA_API_KEY="..."`, эндпоинт `https://ollama.com/api/chat`).
  - Интеграции с кодинг-агентами: `ollama launch claude|codex|opencode`.
- **Точные команды для цитирования:**
  - `ollama pull gemma4:e2b`
  - `ollama run gemma4:e2b`
  - `ollama serve`
  - `curl http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{"model": "gemma4:e2b", "messages": [...], "stream": false}'`

## 7. Ollama Docs — CLI reference (pull / run / list)

- **Название:** Ollama Docs — CLI reference
- **URL:** https://docs.ollama.com/cli
- **Тип:** Первоклассный источник — официальная справка CLI
- **Выжимка:**
  - Ключевые команды для урока: `ollama run gemma4` (скачать + чат), `ollama pull gemma4`, `ollama ls` (список моделей), `ollama ps` / `ollama stop gemma4`, `ollama rm gemma4`, `ollama serve`, `ollama create -f Modelfile` (кастомная модель: `FROM gemma4` + `SYSTEM ...`).
  - Эмбеддинги одной командой: `ollama run embeddinggemma "Hello world"`.
- **Точные команды для цитирования:** `ollama run <model>`, `ollama pull <model>`, `ollama ls`, `ollama ps`, `ollama stop <model>`, `ollama rm <model>`, `ollama serve`, `ollama create -f Modelfile`

## 8. Ollama Docs — API introduction + OpenAI compatibility (localhost:11434/v1)

- **Название:** Ollama Docs — API Introduction; OpenAI compatibility
- **URL:** https://docs.ollama.com/api ; https://docs.ollama.com/api/openai-compatibility
- **Тип:** Первоклассный источник — официальная документация API
- **Выжимка:**
  - Базовые URL: Ollama API — `https://ollama.com/api` (cloud) и `http://localhost:11434/api` (local); OpenAI-совместимый — `https://ollama.com/v1` и `http://localhost:11434/v1`. Локальные запросы — без ключа; `api_key='ollama'` в OpenAI-клиенте игнорируется.
  - OpenAI Chat Completions локально: `curl -X POST http://localhost:11434/v1/chat/completions -d '{"model": "gpt-oss:20b", "messages": [...]}'` или Python `OpenAI(base_url='http://localhost:11434/v1/', api_key='ollama')`.
  - Поддержаны `/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/v1/embeddings`, `/v1/responses` (non-stateful, с v0.13.3); переименования моделей: `ollama cp llama3.2 gpt-3.5-turbo`.
- **Точные команды для цитирования:**
  - `http://localhost:11434/api` и `http://localhost:11434/v1`
  - `curl -X POST http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" -d '{"model": "...", "messages": [...]}'`
  - `ollama cp llama3.2 gpt-3.5-turbo`

## 9. Conventional Commits 1.0.0 — спецификация

- **Название:** Conventional Commits 1.0.0
- **URL:** https://www.conventionalcommits.org/en/v1.0.0/
- **Тип:** Первоклассный источник — официальная спецификация (дополняет дефолтный `OCO_PROMPT_MODULE=conventional-commit`)
- **Выжимка:**
  - Формат: `<type>[optional scope]: <description> [optional body] [optional footer(s)]`; `fix:` → PATCH, `feat:` → MINOR, `BREAKING CHANGE:` или `!` → MAJOR по SemVer.
  - Рекомендованные типы (через @commitlint/config-conventional, Angular-конвенция): `build, chore, ci, docs, style, refactor, perf, test` (+ `feat`, `fix`, `revert`).
  - Примеры: `feat: allow provided config object to extend other configs`, `feat(api)!: send an email...`, `fix: prevent racing of requests`, `docs: correct spelling of CHANGELOG`, `feat(lang): add Polish language`.
  - Связка с opencommit: инструмент генерирует сообщения именно в этом формате из staged diff; альтернатива — `OCO_PROMPT_MODULE=@commitlint`.
- **Для цитирования:** шаблон `<type>[optional scope]: <description>`, примеры выше, связь `fix→PATCH / feat→MINOR / BREAKING CHANGE→MAJOR`.

## 10. BYOK — JetBrains AI Assistant (авторитетное определение паттерна)

- **Название:** JetBrains AI Assistant docs — Bring your own key (BYOK)
- **URL:** https://www.jetbrains.com/help/ai-assistant/bring-your-own-key-byok.html
- **Тип:** Авторитетный источник — документация крупного вендора IDE
- **Выжимка:**
  - Определение: BYOK позволяет использовать модели поддерживаемого AI-провайдера со **своим API-ключом**, без подписки вендора инструмента (у JetBrains — без JetBrains AI subscription).
  - Механика как у opencommit: выбираешь провайдера → вводишь Key → (для OpenAI-compatible) Base URL + Model; для локальных — Base URL локального инстанса (ср. `OCO_API_URL`, `OCO_MODEL`).
  - Подтверждает, что BYOK — отраслевой стандарт, а не хак: тот же паттерн «свой ключ + своя модель/endpoint».
- **Для цитирования:** «use models from a supported AI provider by providing your own API key … without a [vendor] subscription».

## 11. BYOK — Cloudflare AI Gateway (авторитетное определение + механика)

- **Название:** Cloudflare Docs — BYOK (Store Keys), AI Gateway
- **URL:** https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/
- **Тип:** Авторитетный источник — документация инфраструктурного вендора
- **Выжимка:**
  - Определение: BYOK — ключ провайдера хранится **один раз** в дашборде/секрет-сторе, а не в каждом запросе/коде; запросы идут без `Authorization: Bearer YOUR_KEY` (только gateway-авторизация `cf-aig-authorization`).
  - Выгоды дословно: secure storage and limit exposure; easier key rotation; rate/budget limits. Ротация — заменой ключа в дашборде без изменения кода и даунтайма.
  - Параллель с opencommit: `oco config set OCO_API_KEY=...` — тот же «ключ один раз, локально», только вместо дашборда — `~/.opencommit`; `OCO_API_URL` — аналог смены endpoint/провайдера.
- **Для цитирования:** «Instead of including API keys in every request … configure them once in the dashboard»; пример curl с `cf-aig-authorization` без провайдерского ключа.

## 12. BYOK в AI-инструментах — разбор «свой ключ вместо подписки» + отличие от локальных моделей

- **Название:** Calmara Blog — What is BYOK (Bring Your Own Key) AI, and why does it matter? (07.07.2026, upd 21.09.2026)
- **URL:** https://calmara.app/blog/what-is-byok-bring-your-own-key-ai
- **Тип:** Вторичный, но глубокий разбор с первичными ссылками на условия OpenAI/Anthropic/Google; использовать как «1-2 авторитетных объяснения» №2
- **Выжимка:**
  - Quick answer: BYOK = отдаёшь приложению **свой ключ** (OpenAI/Anthropic/Google…), запросы идут под твоим аккаунтом, биллингом и условиями провайдера, а не через общий ключ вендора.
  - Managed vs BYOK: обычно приложение держит один свой ключ и продаёт доступ с наценкой; с BYOK токены считаются на твоём счёте, можно менять модели, ротировать/отзывать ключ из своей консоли.
  - Важно для урока: **BYOK ≠ local** — промпт всё равно уходит в облако провайдера; меняется только «чей контракт управляет поездкой». Если данные не должны покидать машину — только локальная модель (Ollama). Отдельно: API-условия провайдеров защищают сильнее consumer-условий (OpenAI API не учится на данных по дефолту и т.д.).
  - Список BYOK-инструментов 2026 (для контекста): Cursor, Cline, Continue, LibreChat, Open WebUI, Jan, Chatbox, TypingMind, Raycast, Obsidian/Logseq-плагины, GitHub Copilot в VS Code.
- **Для цитирования:** «instead of the app's account, it runs on yours»; «BYOK is not local. Your prompt still travels to a cloud provider»; различие старого (шифрование, AWS KMS/Azure Key Vault) и нового (AI-ключи) значений BYOK.

---

### Готовая шпаргалка для урока (только проверенное)

```bash
# OpenCommit
npm install -g opencommit
oco config set OCO_API_KEY=<your_api_key>
git add <files...> && oco
oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='llama3:8b'
oco config set OCO_API_URL='http://192.168.1.10:11434/api/chat'
oco config set OCO_PROMPT_MODULE=conventional-commit  # или @commitlint
oco hook set   # prepare-commit-msg хук для IDE

# Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gemma4:e2b && ollama run gemma4:e2b
ollama ls && ollama ps
curl http://localhost:11434/api/chat -H "Content-Type: application/json" \
  -d '{"model": "gemma4:e2b", "messages": [{"role": "user", "content": "hi"}], "stream": false}'
curl http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model": "gpt-oss:20b", "messages": [{"role": "user", "content": "hi"}]}'
export OLLAMA_HOST=0.0.0.0   # фикс ECONNREFUSED ::1:11434
```
