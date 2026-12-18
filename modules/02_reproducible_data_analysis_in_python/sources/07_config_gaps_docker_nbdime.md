# Sources: Config gaps, Docker + uv, nbdime, kernel state

> Тема: лёгкий уровень конфигов (YAML/TOML + python-dotenv, .env out of git),
> Twelve-Factor config, Notebook diff/review (nbdime), Jupyter Running Code
> (kernel state, restart), uv + Docker официальный паттерн, data versioning
> minimum (checksums / raw immutable — scope boundary: без DVC как core).
> Все URL ниже проверены через webfetch (контент реально открывается).
> Дата сбора: 2026-10-09.

---

## 1. python-dotenv — GitHub README (лёгкий уровень конфигов, .env out of git)

- **URL:** https://github.com/theskumar/python-dotenv
- **Тип:** official repo / docs (README — канонический источник по python-dotenv)
- **Выжимка:**
  - `pip install python-dotenv`; `load_dotenv()` читает `.env` и кладёт пары в `os.environ`, не перетирая существующие (`override=False` по дефолту, `override=True` чтобы форсировать).
  - Формат `.env` как Bash: `DOMAIN=example.org`, интерполяция `${DOMAIN}`, кавычки, multiline, `export`-префикс; `dotenv_values()` возвращает dict без изменения окружения (удобно для layering: shared + secret + `os.environ`).
  - IPython-интеграция: `%load_ext dotenv` + `%dotenv` (флаги `-o` override, `-v` verbose); CLI `dotenv set/get/list/run --`.
  - Прямая рекомендация: добавить `.env` в `.gitignore`, особенно если там секреты.
  - Позиционируется как 12-factor helper (конфиг из env, `.env` только для dev-удобства).
- **Цитировать:** Getting Started (`load_dotenv()` + дефолты); Load configuration without altering the environment (`dotenv_values` layering); Load .env files in IPython; File format; «add `.env` to your `.gitignore`».

## 2. The Twelve-Factor App — III. Config (secrets out of code, канон)

- **URL:** https://12factor.net/config
- **Тип:** official methodology (Heroku / Adam Wiggins)
- **Выжимка:**
  - Config = всё, что варьируется между deploys (credentials, resource handles, per-deploy hostname); strict separation of config from code.
  - Litmus test: кодовую базу можно открыть в open source в любой момент без компрометации credentials.
  - Config-файлы вне VCS (`config/database.yml`) — лучше констант в коде, но слабее env vars: легко закоммитить по ошибке, расползаются по форматам/местам, language-specific.
  - Канон: хранить config в environment variables — меняются без смены кода, не попадают в репо случайно, language- и OS-agnostic.
  - Группировка по «environments» (development/test/production/joes-staging) не масштабируется; env vars — гранулярные ортогональные контролы на каждый deploy.
- **Цитировать:** определение config; litmus test open-source; критика uncommitted config files; «stores config in environment variables»; anti-pattern grouped environments.

## 3. nbdime — official docs, index (content-aware diff/merge ноутбуков)

- **URL:** https://nbdime.readthedocs.io/en/latest/
- **Тип:** official docs
- **Выжимка:**
  - Проблема: `.ipynb` — JSON-текст, но line-based diff даёт мусор (показан плохой пример); nbdime — content-aware diff/merge: понимает структуру ноутбука.
  - Умности: скрывает base64-картинки в терминале, переиспользует существующие diff-инструменты для inputs/outputs, рендерит image-diffs в web, авто-резолвит execution counters.
  - Quickstart: `pip install nbdime`; `nbdiff a.ipynb b.ipynb`; `nbdiff-web a.ipynb b.ipynb` (rich web-рендер).
  - Git-интеграция одной командой: `nbdime config-git --enable --global` (drivers + tools для diff и merge).
  - Merge-конфликт превращается в валидный ноутбук с маркерами + `nbdime mergetool` (web GUI для резолва).
- **Цитировать:** Why is nbdime needed? (плохой vs хороший diff); Quickstart (`nbdiff`, `nbdiff-web`); Git integration quickstart (`config-git`, `mergetool`).

## 4. nbdime — Version control integration (git drivers/tools, что цитировать для review-процесса)

- **URL:** https://nbdime.readthedocs.io/en/latest/vcs.html
- **Тип:** official docs (subpage)
- **Выжимка:**
  - Два механизма: drivers (nbdime выполняет diff/merge: `git-nbdiffdriver`, `git-nbmergedriver`) и tools (только показ: `nbdiff-web`, `git-nbmergetool`).
  - `nbdime config-git (--enable|--disable) [--global|--system]` настраивает всё разом; без флагов — только текущий репозиторий.
  - После настройки обычный `git diff` для `.ipynb` идёт через nbdime CLI-diff; мерджи ноутбуков — через nbdime-драйвер без extra-команд.
  - Web-просмотр: `nbdiff-web [<commit> [<commit>]] [<path>]`; резолв: `git mergetool --tool nbdime -- *.ipynb` (алиас `nbdime mergetool`); warning: `--set-default` дёргает nbdime и на не-ноутбуках — звать селективно.
  - Ручная регистрация через `.gitconfig` (`[diff "jupyternotebook"]`, `[merge "jupyternotebook"]`) + `.gitattributes` (`*.ipynb diff=/merge=jupyternotebook`).
- **Цитировать:** Git integration (drivers vs tools); Usage (`git diff`, `nbdiff-web`, `mergetool`); Diff driver / Merge driver manual registration (`.gitattributes` сниппеты).

## 5. Jupyter Notebook — Running Code (kernel state, restart, Run All — официальный источник)

- **URL:** https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html
- **Тип:** official docs (example notebook, rendered)
- **Выжимка:**
  - Каждый notebook привязан к ровно одному kernel; код выполняется в отдельном процессе (Kernel), который можно interrupt/restart.
  - «The kernel maintains the state of a notebook's computations. You can reset this state by restarting the kernel» — каноническая цитата про hidden state.
  - Cell menu: Run and Select Below / Insert Below / Run All / Run All Above / Run All Below — словарь для инструкций «Restart & Run All».
  - Output асинхронный (стримится по мере генерации); большие выводы коллапсятся/скроллятся — аргумент чистить outputs перед коммитом.
  - `sys.stdout` / `sys.stderr` показываются как текст в output area (понимание execution_count + outputs в JSON-диффе).
- **Цитировать:** Managing the Kernel; Restarting the kernels (reset state); Cell menu (Run All variants).

## 6. Jupyter Notebook — The Jupyter Notebook doc (сессия, kernel живёт после закрытия браузера)

- **URL:** https://jupyter-notebook.readthedocs.io/en/stable/notebook.html
- **Тип:** official docs
- **Выжимка:**
  - Открытый notebook = ровно одна интерактивная сессия, подключённая к kernel; kernel остаётся активным при закрытом браузере, переоткрытие переподключается к тому же kernel (источник stale-state багов).
  - Dashboard-маркер: активный kernel → кнопка `Shutdown`, иначе `Delete` — как увидеть висячие kernels.
  - Interrupt: Kernel → Interrupt (`i,i`); Restart: Kernel → Restart (`0,0`) — канонические хоткеи для урока.
  - Trust-модель: подпись trusted notebooks, `jupyter trust mynotebook.ipynb` — почему HTML/JS-вывод может не показаться после pull чужого ноутбука.
  - `.ipynb` — JSON, version-controllable (мостик к nbdime-разделу).
- **Цитировать:** Opening notebooks (exactly one session, kernel survives browser close); Basic workflow (Interrupt/Restart); Trusting Notebooks (`jupyter trust`).

## 7. uv — Using uv in Docker (официальный Docker-паттерн)

- **URL:** https://docs.astral.sh/uv/guides/integration/docker/
- **Тип:** official docs (guide)
- **Выжимка:**
  - Установка uv в образе: `COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/` (пинать версию тегом `:0.12.24` или SHA для reproducible builds); пример-проект `astral-sh/uv-docker-example`.
  - Установка проекта: `COPY . /app` + `ENV UV_NO_DEV=1` + `RUN uv sync --locked`; `.venv` обязательно в `.dockerignore` (venv платформо-зависим, пересоздаётся в образе).
  - Запуск: `CMD ["uv", "run", "my_app"]` либо `ENV PATH="/app/.venv/bin:$PATH"`; опция `UV_PROJECT_ENVIRONMENT` для system-env без активации.
  - Оптимизация слоёв: `uv sync --frozen --no-install-project` на смонтированном только `uv.lock` (зависимости кэшируются отдельно), затем `COPY . /app` + `uv sync --locked`; для workspaces — `--no-install-workspace`.
  - Кэширование: `--mount=type=cache,target=/root/.cache/uv` + `ENV UV_LINK_MODE=copy`; байткомпайл `UV_COMPILE_BYTECODE=1` / `--compile-bytecode`; provenance-верификация через `gh attestation verify` / cosign.
- **Цитировать:** Installing uv (COPY --from + pin); Installing a project (`uv sync --locked`, `.dockerignore`); Intermediate layers (`--no-install-project`, cache mount); Using the environment (`uv run` vs PATH).
