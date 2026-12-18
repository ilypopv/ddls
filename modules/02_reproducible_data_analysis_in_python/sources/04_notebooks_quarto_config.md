# Sources — Notebooks, Quarto, Configuration (Lesson 04)

> Тема: Separating Notebooks from Source Code · Notebook Hygiene · Configuration and Parameterization · Reproducible Reporting with Quarto
> Все URL проверены через webfetch (200 OK) 2026-10-09. Redirect'ов не было.

---

## 1. Quarto — Parameters (официальная документация)

- **URL:** https://quarto.org/docs/computations/parameters.html
- **Тип:** официальная документация (первичный источник)
- **Выжимка:** Как объявлять параметры: Jupyter — ячейка с тегом `parameters` и дефолтами (синтаксис Papermill), Knitr — `params:` в YAML-шапке, Julia — `params:` в YAML. Рендер с переопределением: `quarto render document.ipynb -P alpha:0.2 -P ratio:0.3` или `quarto render document.qmd --execute-params params.yml`.
- **Что цитировать:** определение параметров для Jupyter vs Knitr; команды `-P` / `--execute-params`; фразу про injected cell, переопределяющую дефолты.

## 2. Quarto — CLI `render` (официальная документация)

- **URL:** https://quarto.org/docs/cli/render.html
- **Тип:** официальная документация CLI (первичный источник)
- **Выжимка:** Справочник `quarto render [input]`: флаги `-P/--execute-param KEY:VALUE`, `--execute-params YAML`, `--execute/--no-execute`, `--execute-dir`, `--execute-daemon`, `--cache/--no-cache/--cache-refresh`, `-M` metadata, `--to`, `--output`. Примеры рендера `.qmd`, `.ipynb`, проекта.
- **Что цитировать:** таблицу опций `--execute-param(s)`; замечание, что `.ipynb` рендерится без исполнения ячеек по умолчанию (нужен `--execute` — см. источник 3).

## 3. Quarto — Using Python / Jupyter integration (официальная документация)

- **URL:** https://quarto.org/docs/computations/python.html
- **Тип:** официальная документация (первичный источник)
- **Выжимка:** Quarto исполняет ```` ```{python} ```` через Jupyter-ядро; `quarto render notebook.ipynb` по умолчанию НЕ исполняет ячейки (предполагается, что исполнены в редакторе), для исполнения — `--execute` или `execute: enabled: true` в YAML. Описаны `quarto preview`, выбор ядра (`jupyter: python3` / kernelspec), daemon-ядро, кэширование (Jupyter Cache) и freeze.
- **Что цитировать:** поведение `.ipynb` без `--execute`; настройку ядра; связку Quarto ↔ JupyterLab/VS Code/Positron.

## 4. Quarto — Execution Options (официальная документация)

- **URL:** https://quarto.org/docs/computations/execution-options.html
- **Тип:** официальная документация (первичный источник)
- **Выжимка:** Опции исполнения глобально (front-matter `execute:`) и на ячейку (`#|`): `eval/echo/output/warning/error/include`, `cache`, `freeze`, `keep-md/keep-ipynb`, `echo: fenced`, engine binding (`.qmd`/`.ipynb`), shell-команды, conditional execution через `QUARTO_EXECUTE_INFO`.
- **Что цитировать:** `echo: false`, `freeze: true/auto` для проектов, `cache: true` + `--cache-refresh` — как делать отчёты воспроизводимыми и быстрыми.

## 5. Posit Blog — Automating Quarto reports with parameters (Jadey Ryan, 2024)

- **URL:** https://posit.co/blog/parameterized-quarto
- **Тип:** кейс + how-to от Posit (авторитетный вторичный источник)
- **Выжимка:** Реальный кейс (300+ soil-health отчётов фермерам из одного `.qmd`-шаблона, HTML+PDF). Спектр автоматизации manual → fully automated. Roadmap: hard-code → defaults → замена на params → рендер одного → edge cases → скрипт `quarto::quarto_render()` / `purrr::pwalk()` или bash для всех вариантов. Параметры как «функция»: шаблон = функция, параметры = вход, отчёты = выход.
- **Что цитировать:** диаграмму спектра автоматизации; workflow из 7 шагов (включая extreme cases); примеры `-P` / `--execute-params` / `execute_params=list(...)`.

## 6. Papermill — Parameterize (официальная документация)

- **URL:** https://papermill.readthedocs.io/en/latest/usage-parameterize.html
- **Тип:** официальная документация инструмента (первичный источник)
- **Выжимка:** Стандарт тега `parameters` (Notebook: View → Cell Toolbar → Tags; JupyterLab: property inspector). Papermill вставляет ячейку `injected-parameters` сразу после `parameters` с переопределениями; без тега — в начало. Caveat: взаимозависимые параметры не пересчитываются (пример `a=1; twice=a*2` с `-p a 9` даёт `twice=2`).
- **Что цитировать:** механику `parameters` → `injected-parameters`; тот же синтаксис использует Quarto для Jupyter (мостик Papermill ↔ Quarto).

## 7. Russ Poldrack — Best practices for using Jupyter notebooks (Better Code, Better Science)

- **URL:** https://russpoldrack.substack.com/p/best-practices-for-using-jupyter
- **Тип:** авторитетный гайд (проф. Stanford, открытая книга CC-BY-NC; первичный для notebook hygiene + граница notebook/.py)
- **Выжимка:** 6 правил: (1) habitually Restart & Run All — единственный надёжный способ убрать out-of-order execution и stale state; (2) короткие ноутбукi; (3) параметры в ячейке сверху; (4) выносить функции в `.py`-модули — иначе глобальный scope тянет hidden state в функции + нет тестов; пример `NameError` после выноса; (5) избегать `%autoreload` (непонятно, какая версия кода породила значение); (6) менеджер окружений (`uv`/др.).
- **Что цитировать:** правило Restart & Run All дословно; аргумент про globals leak + тестируемость как обоснование границы notebook vs tested source code; совет «не доверять выводу без batch-исполнения» (комментарий про nbconvert/papermill).

## 8. Carpenter-Singh Lab (Broad Institute) — Best Practices for Jupyter Notebook

- **URL:** https://carpenter-singh-lab.broadinstitute.org/blog/best-practices-jupyter-notebook
- **Тип:** лабораторный гайд, Broad Institute (авторитетный вторичный источник, life science!)
- **Выжимка:** Top-down execution (сначала Restart kernel, потом Run All — ловит использование несозданных переменных); маленькие ноутбуки + промежуточные файлы; функции с docstring → вынос в `.py` и импорт как модули; `requirements.txt` с версиями; версионирование через git + nbdime/reviewNB/JupyterLab Git; интерактивные визуализации отдавать как HTML.
- **Что цитировать:** связку Restart → Run All → reproducibility; вынос функций в `.py`; `requirements.txt` и nbdime как гигиену ревью.

## 9. Hydra — Getting Started (официальная документация)

- **URL:** https://hydra.cc/docs/intro/
- **Тип:** официальная документация фреймворка (первичный источник)
- **Выжимка:** Иерархическая композиция YAML-конфигов (`conf/config.yaml` + `defaults: [db: mysql]` + группы `db/mysql.yaml`, `db/postgresql.yaml`), декоратор `@hydra.main(config_path, config_name)`, переопределение из CLI (`python my_app.py db.user=root db.pass=1234`, `db=postgresql db.timeout=20`), multirun `--multirun db=mysql,postgresql`.
- **Что цитировать:** пример композиции + CLI-override как канон «externalize params вместо hard-code»; multirun для sweeps.

## 10. Python — `argparse` (официальная документация стандартной библиотеки)

- **URL:** https://docs.python.org/3/library/argparse.html
- **Тип:** официальная документация языка (первичный источник)
- **Выжимка:** `ArgumentParser` / `add_argument()` / `parse_args()`: positional vs optional, `type/choices/default/required/help`, автогенерация `--help` и сообщений об ошибках. Рекомендуемый stdlib-путь для CLI небольших скриптов (ступенька перед YAML/Hydra).
- **Что цитировать:** минимальный пример `parser.add_argument('filename')` + `parse_args()`; связку «argparse для простых скриптов → YAML/Hydra для экспериментов».

---

## Как использовать в уроке

- **Notebook Hygiene:** источники 7, 8 (+ Jupyter Running Code как фон: kernel держит state, restart сбрасывает — https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html).
- **Separating Notebooks from Source Code:** источники 7 (globals leak, тесты), 8 (функции → `.py`).
- **Configuration/Parameterization:** источники 9 (Hydra/YAML), 10 (argparse), 6 (Papermill params), 7-п.3 (params cell сверху).
- **Reproducible Reporting with Quarto:** источники 1–5.
- Обязательные цитаты quarto.org в слайдах: 1 (params), 2 (render CLI), 3 (Jupyter integration).
