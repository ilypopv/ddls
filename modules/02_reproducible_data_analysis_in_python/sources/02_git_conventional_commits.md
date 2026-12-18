# Источники: Version Control with Git, Conventional Commits, GitHub/GitLab best practices

> Урок 2 — Reproducible Data Analysis in Python. Только проверенные URL (webfetch OK, 09.10.2026).

## 1. Git — git-commit Documentation (официальная справка)

- **URL:** https://git-scm.com/docs/git-commit
- **Тип:** официальная документация Git
- **Выжимка:**
  - `git commit` создаёт коммит из содержимого индекса (staging area) с сообщением — прямой потомок HEAD.
  - Поддерживает `-m` (сообщение), `--amend` (исправить последний коммит), `--allow-empty`, подпись, trailers.
  - Разделяет subject/body: короткий заголовок + пустая строка + тело — основа читаемой истории.
  - Связанные команды: `git add`, `git status`, `git log`, `git-interpret-trailers` (футеры типа `Refs:`, `BREAKING CHANGE:`).
  - Актуальная версия справки — Git 2.55.0 (проверено на странице).
- **Что цитировать в уроке:** определение коммита как снапшота + требование осмысленного сообщения; `--amend` только для локальных коммитов.

## 2. Git — gitignore Documentation (официальная справка)

- **URL:** https://git-scm.com/docs/gitignore
- **Тип:** официальная документация Git
- **Выжимка:**
  - `.gitignore` описывает намеренно неотслеживаемые файлы; уже отслеживаемые файлы НЕ затрагиваются (см. NOTES).
  - Порядок приоритетов: командная строка → `.gitignore` в каталоге/родителях → `$GIT_DIR/info/exclude` → `core.excludesFile` (`~/.config/git/ignore`).
  - Паттерны в `.gitignore` — версионируются и раздаются через `clone`; локальные — в `info/exclude`, глобальные — в `core.excludesFile`.
  - Поддерживает `*`, `?`, `**`, `!` (ре-инклюд), директории с `/`.
  - `git check-ignore`, `git status --ignored` — проверка, почему файл игнорируется.
- **Что цитировать в уроке:** «игнорируй генерируемые артефакты» — правило воспроизводимости: в репозиторий код+данные-инструкции, а не `.pyc`, `dist/`, `.ipynb_checkpoints`.

## 3. Pro Git Book — Branches in a Nutshell (официальная книга)

- **URL:** https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell
- **Тип:** официальная книга Pro Git (git-scm.com/book)
- **Выжимка:**
  - Ветка в Git — лёгкий movable pointer на коммит (файл из ~41 байта), а не копия каталога.
  - `git branch <name>` создаёт указатель; `HEAD` указывает на текущую ветку; `git checkout`/`switch` двигает HEAD.
  - Диаграмма `master` → `testing`: коммиты `98ca9` → `34ac2` → ответвление `87ab2` — как читать `git log --all --graph --decorate`.
  - Дешёвые ветки делают нормой feature-ветки под каждую задачу.
  - Глава — база для GitHub Flow / GitLab Flow в уроке.
- **Что цитировать в уроке:** схема «ветка = указатель», команды создания/переключения; почему студентам делать отдельную ветку на упражнение.

## 4. Conventional Commits 1.0.0 — спецификация

- **URL:** https://www.conventionalcommits.org/en/v1.0.0/
- **Тип:** официальная спецификация
- **Выжимка:**
  - Формат: `<type>[optional scope]: <description>` + опциональные body и footer(s); пример `feat(api)!: send an email…`.
  - Обязательные типы: `feat` (новая фича → MINOR по SemVer), `fix` (багфикс → PATCH); остальные (`docs:`, `chore:`, `refactor:`, `test:`…) разрешены.
  - Scope в скобках: `fix(parser):`; `!` перед `:` или футер `BREAKING CHANGE:` = MAJOR.
  - Футеры в формате git trailers (`Reviewed-by: Z`, `Refs: #123`); регистр не важен, кроме `BREAKING CHANGE`.
  - Польза: автогенерация CHANGELOG, авто-бамп SemVer, триггер CI, структурированная история для рев Quest.
- **Что цитировать в уроке:** дословно структуру + таблицу `fix→PATCH / feat→MINOR / BREAKING→MAJOR`; примеры `docs: correct spelling of CHANGELOG`, `feat(lang): add Polish language`; FAQ про squash-workflow (мейнтейнер чистит сообщения при мерже).

## 5. GitHub Flow — GitHub Docs (официальный гайд)

- **URL:** https://docs.github.com/en/get-started/using-github/github-flow
- **Тип:** официальная документация GitHub
- **Выжимка:**
  - Лёгкий branch-based workflow: создать ветку с коротким описательным именем → коммитить → PR → ревью → merge → удалить ветку.
  - Каждый коммит — изолированное завершённое изменение (пример: переименование переменной и тесты — разные коммиты, чтобы точечно revert'ить).
  - Отдельная ветка на каждый набор несвязанных изменений; PR = summary + проблема + ссылки/картинки, link issues ключевыми словами.
  - Ревью обязательно в части репозиториев; checks на PR ловят ошибки до merge; branch protection может требовать аппрувы.
  - История комментариев и коммитов в PR сохраняется после merge для будущих контрибьюторов.
- **Что цитировать в уроке:** 6 шагов GitHub Flow + правило «один коммит = одно изолированное изменение» + «отдельная ветка на несвязанные изменения» — минимальная дисциплина для упражнений.

## 6. Ignoring files — GitHub Docs (официальный гайд + связь с gitignore)

- **URL:** https://docs.github.com/en/get-started/getting-started-with-git/ignoring-files
- **Тип:** официальная документация GitHub
- **Выжимка:**
  - `.gitignore` в корне репозитория; коммитить его, чтобы правила делились со всеми, кто клонирует.
  - GitHub рекомендует официальные шаблоны из репозитория `github/gitignore` + генератор gitignore.io.
  - Уже закоммиченный файл сначала `git rm --cached FILENAME`, потом правило в `.gitignore`.
  - Глобальный игнор: `~/.config/git/ignore`; чисто локальный без коммита: `.git/info/exclude`.
  - Ссылки для дальнейшего чтения: Pro Git «Ignoring files», `git-scm.com/docs/gitignore`, коллекция шаблонов.
- **Что цитировать в уроке:** чеклист «создал `.gitignore` → закоммитил → `git rm --cached` для уже попавших артефактов»; ссылка на `github/gitignore`.

## 7. Python.gitignore — github/gitignore (официальный шаблон)

- **URL:** https://github.com/github/gitignore/blob/main/Python.gitignore
- **Тип:** официальный шаблон .gitignore (репозиторий github/gitignore)
- **Выжимка:**
  - Покрывает: `__pycache__/`, `*.py[codz]`, `*.so`, `build/`, `dist/`, `*.egg-info/`, `.venv/`, `venv/`, `.env`.
  - Тесты/качество: `.coverage`, `htmlcov/`, `.pytest_cache/`, `.tox/`, `.nox/`, `.hypothesis/`, `.ruff_cache/`, `.mypy_cache/`.
  - Ноутбуки/данные-артефакты: `.ipynb_checkpoints`, `celerybeat-*`, `*.rdb`, `/site` для mkdocs.
  - Lock-файлы (`Pipfile.lock`, `uv.lock`, `poetry.lock`) — комментировать осознанно: для reproducible apps коммитить, для библиотек чаще игнорить.
  - IDE вынесены в `Global/` (JetBrains, VS Code) — подключать отдельно, не раздувать проектный файл.
- **Что цитировать в уроке:** готовый стартовый `.gitignore` для Python/data-проекта + правило «никогда не коммитим `.venv/`, `__pycache__/`, `.ipynb_checkpoints`, `data/raw` большие файлы».

## 8. What is GitLab Flow? — GitLab (официальный обзор)

- **URL:** https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/
- **Тип:** официальная документация/обзор GitLab
- **Выжимка:**
  - Упрощённая альтернатива GitFlow: всё идёт в `main`, плюс `production`/`stable`/release-ветки (`v1`, `v2`) и pre-production цепочки (`main → test → acceptance → production`).
  - Feature-driven development + feature branches + issue tracking в одной системе; коммиты текут downstream, каждый тестируется во всех окружениях.
  - Меньше оверхеда на релизы/теги/мержи, чем в GitFlow; масштабируется на команды любого размера.
  - Связанная страница best practices: feature-ветки вместо прямых коммитов в `main`, тесты каждого коммита, code review до merge, деплой по веткам/тегам.
- **Что цитировать в уроке:** контраст GitHub Flow vs GitLab Flow vs GitFlow одной схемой; когда студенту достаточно GitHub Flow, а когда нужен production-бренч.

## 9. Merge requests workflow — GitLab Docs (best practices: small MRs, commit messages)

- **URL:** https://docs.gitlab.com/development/contributing/merge_request_workflow/
- **Тип:** официальная документация GitLab (гайд контрибьютора)
- **Выжимка:**
  - Keep it simple: MR как можно меньше; большой фиче — декомпозиция на минимальные ценные MR (backend отдельно, UI отдельно, рефактор по частям).
  - Small MR → быстрее ревью → выше качество; качество важнее «красивого короткого лога»; ссылка на Kubernetes «How to get faster PR reviews».
  - Commit message guidelines (по Chris Beams): subject ≤72 символов, с заглавной, без точки, ≥3 слов, без эмодзи; blank line между subject и body; тело при 30+ строк в 3+ файлах; ≤10 коммитов на MR, иначе stacked MRs.
  - Acceptance criteria: одно MR = один issue/фича, логически организованные коммиты или squash, тесты, без деградации perf.
  - Определяет минимальную научную дисциплину: маленькие ревьюируемые инкременты вместо «мега-коммита в конце семестра».
- **Что цитировать в уроке:** правило «~200 строк / ≤10 коммитов / один issue на MR» + шаблон commit message (subject 72 + body why-not-how).

---

### Как использовать в уроке 2 (черновик для автора)

- Блок «Коммиты»: источник 1 (что такое коммит) + источник 4 (формат Conventional Commits) + источник 9 (лимиты длины/subject-правила).
- Блок «Ветки и PR/MR»: источник 3 (механика веток) + источник 5 (GitHub Flow по шагам) + источник 8 (GitLab Flow как расширение).
- Блок «Игнорируй сгенерированное»: источник 2 (приоритеты и синтаксис) + источник 6 (куда класть + `git rm --cached`) + источник 7 (готовый Python-шаблон).
- Упражнение-минимум: ветка на задачу → 1–3 маленьких коммита в стиле `feat/fix/docs` → PR/MR → `.gitignore` из шаблона 7.
