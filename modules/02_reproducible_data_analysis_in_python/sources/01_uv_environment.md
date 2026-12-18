# Sources: Environment and Dependency Management with uv

> Тема: reproducible data analysis in Python — `uv init / add / lock / sync / run`,
> `pyproject.toml` + `uv.lock`, Python version pinning (`.python-version`),
> lockfile-концепция, uv vs pip/conda/poetry.
> Все URL ниже проверены через webfetch (контент реально открывается).
> Дата сбора: 2026-10-09.

---

## 1. uv — Introduction (официальный обзор)

- **URL:** https://docs.astral.sh/uv/
- **Тип:** official docs
- **Чем полезен для урока:**
  - Одностраничный обзор: чем uv заменяет pip, pip-tools, pipx, poetry, pyenv, virtualenv.
  - Канонические quickstart-примеры: `uv init example`, `uv add ruff`, `uv run ruff check`, `uv lock`, `uv sync`.
  - Python version management: `uv python install 3.10 3.11 3.12`, `uv python pin 3.11`, `uv venv --python 3.12.0`.
  - pip-интерфейс: `uv pip compile --universal`, `uv venv`, `uv pip sync requirements.txt` (мост для миграции).
  - Бенчмарки 10–100x vs pip — мотивация «почему не pip».
- **Цитировать разделы/команды:** Highlights; Projects (`uv init/add/run/lock/sync`); Python versions (`uv python pin`); The pip interface.

## 2. Installing uv (официальная инструкция по установке)

- **URL:** https://docs.astral.sh/uv/getting-started/installation/
- **Тип:** official docs
- **Чем полезен для урока:**
  - Канонические команды установки: `curl -LsSf https://astral.sh/uv/install.sh | sh` (macOS/Linux), `irm https://astral.sh/uv/install.ps1 | iex` (Windows).
  - Альтернативы: PyPI (`pipx install uv` / `pip install uv`), Homebrew, WinGet, Scoop, Docker, Cargo.
  - `uv self update` для standalone-установки; shell autocompletion (`uv generate-shell-completion`).
  - Важно для аудитории курса: установка без Rust/Python, кроссплатформенность.
- **Цитировать разделы/команды:** Installation methods → Standalone installer; Upgrading uv (`uv self update`).

## 3. Working on projects (главный гайд: init → add → run → sync)

- **URL:** https://docs.astral.sh/uv/guides/projects/
- **Тип:** official docs (guide)
- **Чем полезен для урока — ядро урока 2:**
  - `uv init hello-world` / `uv init` в существующей папке; структура проекта.
  - Файловая модель: `pyproject.toml` (широкие требования), `.python-version` (дефолтный интерпретатор), `.venv`, `uv.lock` (точные резолвленные версии, коммитить в VCS, руками не редактировать).
  - `uv add requests` (+ варианты: `'requests==2.31.0'`, git-зависимость, `uv add -r requirements.txt`); `uv remove requests`; `uv lock --upgrade-package requests`.
  - `uv run` — перед каждым запуском проверяет lockfile vs `pyproject.toml` и окружение vs lockfile; гарантия locked-версий. Альтернатива: `uv sync` + активация `.venv`.
- **Цитировать разделы/команды:** Creating a new project; Project structure (все 4 подсекции); Managing dependencies; Running commands.

## 4. Locking and syncing (концепция lockfile — сердце reproducibility)

- **URL:** https://docs.astral.sh/uv/concepts/projects/sync/
- **Тип:** official docs (concept)
- **Чем полезен для урока:**
  - Определения: locking = резолв зависимостей в lockfile; syncing = установка подмножества из lockfile в project environment.
  - Автоматичность: `uv run` / `uv tree` лочат и синкают сами; отключение через `--locked` (ошибка вместо обновления), `--frozen` (ставить как есть), `--no-sync`.
  - Проверка свежести: `uv lock --check` (= `--locked` для других команд); lockfile НЕ устаревает от выхода новых версий — только явный upgrade.
  - Upgrade-политика: `uv lock --upgrade`, `--upgrade-package <pkg>[==ver]`; ограничения рамками constraints; то же для git-зависимостей (SHA vs branch).
  - Exact vs inexact sync: `uv sync` удаляет extraneous-пакеты по умолчанию (`--inexact` чтобы оставить); `uv run` наоборот (`--exact` чтобы чистить).
- **Цитировать разделы/команды:** Automatic lock and sync; Checking the lockfile (`uv lock --check`); Syncing the environment; Upgrading locked package versions; Exporting the lockfile (`uv export`).

## 5. Managing dependencies (uv add / remove, источники, groups)

- **URL:** https://docs.astral.sh/uv/concepts/projects/dependencies/
- **Тип:** official docs (concept)
- **Чем полезен для урока:**
  - Поля зависимостей: `project.dependencies`, `project.optional-dependencies` (extras), `dependency-groups` (PEP 735, dev-зависимости), `tool.uv.sources`.
  - `uv add httpx` пишет constraint вида `httpx>=0.27.2`; смена constraint vs смена locked-версии (`--upgrade-package` чтобы форсировать).
  - Platform-specific зависимости через environment markers: `"jax; sys_platform == 'linux'"`.
  - Dev-зависимости: `uv add --dev pytest` → группа `dev` в `[dependency-groups]`; `--group lint ruff`; дефолтные группы и `tool.uv.default-groups`.
  - Sources: index / git (`--tag/--branch/--rev`), URL, path, workspace — с примерами `pyproject.toml`.
- **Цитировать разделы/команды:** Dependency fields; Adding/Removing/Changing dependencies; Platform-specific dependencies; Development dependencies (dependency groups); Dependency sources.

## 6. Python versions ( managed vs system, .python-version, pin)

- **URL:** https://docs.astral.sh/uv/concepts/python-versions/
- **Тип:** official docs (concept)
- **Чем полезен для урока:**
  - Managed (ставит сам uv, python-build-standalone) vs system (все остальное, включая pyenv) установки.
  - Форматы запроса версии: `3`, `3.12`, `3.12.3`, `>=3.12,<3.13`, `cpython@3.12`, путь к исполняемому файлу.
  - `.python-version` файл: поиск вверх по дереву, `uv python pin 3.13` (+ `--global`); не выходит за границы проекта/workspace.
  - `uv python install 3.12.3 / 3.12 / '>=3.8,<3.10'`; `uv python list`, `uv python find`; `requires-python` в `pyproject.toml` уважаeтся при project-командах.
  - `python-preference = "only-managed"` — способ отвязать проект от Anaconda-интерпретатора (важно для conda-мигрантов).
- **Цитировать разделы/команды:** Managed and system Python installations; Requesting a version + Python version files (`uv python pin`); Installing a Python version (`uv python install`); Project Python versions.

## 7. uv vs pip — Real Python (сравнение + бенчмарки + reproducibility)

- **URL:** https://realpython.com/uv-vs-pip/
- **Тип:** guide (сторонний, глубокий туториал с замерами)
- **Чем полезен для урока:**
  - Таблица-метрики uv vs pip: скорость (JupyterLab 2.6s vs 21.4s), reproducibility, удаление транзитивных зависимостей, зрелость экосистемы, лицензия/управление (Astral vs PyPA).
  - Почему `pip freeze > requirements.txt` ломает reproducibility: смешивает direct/transitive/dev, непереносим между платформами, конфликты при параллельной работе; `pip-tools` как костыль.
  - uv-подход: `uv init` → `uv add "flask>=2.0" "requests==2.31.0"` → `uv.lock` → `uv sync` на другой машине; lockfile обновляется сам при add/remove.
  - `uv remove` чистит транзитивные зависимости, `pip uninstall` оставляет мусор — важно для долгоживущих научных окружений.
  - Decision table «когда pip, когда uv» — готовый слайд для урока.
- **Цитировать разделы/команды:** Metrics Comparison; Reproducible Installs (`pip freeze` vs `uv.lock` + `uv sync`); Removal of Transitive Dependencies; Decision Table.

## 8. How to use a uv lockfile for reproducible Python environments (pydevtools Handbook)

- **URL:** https://pydevtools.com/handbook/how-to/how-to-use-a-uv-lockfile-for-reproducible-python-environments/
- **Тип:** guide (практический how-to, verified with uv 0.12)
- **Чем полезен для урока — лучший источник про «unpinned ломает воспроизводимость»:**
  - `uv.lock` — universal lockfile (одни версии на Linux/macOS/Windows, разные архитектуры и Python); никогда не редактировать руками; коммитить в git.
  - Опасный дефолт: голый `uv sync` тихо пере-резолвит; в CI только `uv sync --locked` (ошибка при дрейфе) или `--frozen` (ставить как есть без проверки); env-флаги `UV_LOCKED=1` / `UV_FROZEN=1`.
  - Когда перелочить: ручная правка `pyproject.toml`, pull чужих изменений, `uv lock --upgrade` / `--upgrade-package` / `--dry-run`; `uv lock --check` и `uv sync --check` как pre-deploy gate.
  - Docker-паттерн: `COPY pyproject.toml uv.lock ./` → `RUN uv sync --locked --no-install-project` → `COPY . .` → `RUN uv sync --locked` (кэширование слоя зависимостей).
  - Экспорт для чужих инструментов: `uv export --format requirements.txt / pylock.toml / cyclonedx1.5`; разбор типовых ошибок (stale lockfile, missing lockfile, unsatisfiable resolution).
- **Цитировать разделы/команды:** Create your first lockfile; Sync your environment (`--locked/--frozen`); Re-lock when resolution inputs change (`uv lock --check`); Lock the same versions in CI and Docker; Fix common lockfile errors.

## 9. How do uv and conda compare? (pydevtools Handbook — uv vs conda для научных проектов)

- **URL:** https://pydevtools.com/handbook/explanation/how-do-uv-and-conda-compare/
- **Тип:** guide / explanation (сравнение для scientific Python)
- **Чем полезен для урока:**
  - Ключевое различие: uv тянет wheels с PyPI; conda — пакеты (включая C/Fortran-библиотеки, R, CLI-утилиты) из channels (conda-forge / Anaconda default).
  - Side-by-side таблица: lockfile (`uv.lock` из коробки, кроссплатформенный, vs `conda list --explicit` только same-platform / `conda-lock` отдельным инструментом); конфиг (`pyproject.toml` vs `environment.yml`); скорость (~4s vs ~40s на 4-пакета scientific stack, cold).
  - Licensing-подводный камень: Anaconda default channel платный для орг. >200 сотрудников; Miniforge+conda-forge бесплатен; uv/PyPI без таких условий.
  - Project-local `.venv` + `uv run` (смена проекта = смена папки) vs именованные центральные envs + `conda activate`; сосуществование и ловушка наследования Anaconda-интерпретатора (`python-preference = "only-managed"`).
  - Когда conda всё ещё нужен: GDAL-стек с CLI, полный CUDA toolkit с `nvcc`, компиляторы; PyTorch при этом ставится через uv (wheels бандлят CUDA runtime).
- **Цитировать разделы/команды:** Side-by-side comparison; Where your packages come from; How reproducible is each?; Can uv and Anaconda coexist? (`python-preference`); How does each handle CUDA, GDAL, and compiled dependencies?
