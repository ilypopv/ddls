# Источники: гигиена PRов — удаление веток, squash merge, `git branch --delete-merged`

Подборка для урока 2 (воспроизводимый анализ данных в Python). Все URL проверены через webfetch 09.10.2026.

---

## 1. GitHub Docs — About pull request merges

- **URL:** https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges
- **Тип:** официальная документация (первичный источник)
- **Выжимка:**
  - Три стратегии: **Merge commit** (`--no-ff`, сохраняет все коммиты + явная точка merge), **Squash and merge** (все коммиты в один, fast-forward), **Rebase and merge** (по одному коммиту поверх base, линейная история, новые SHA).
  - Merge commit — когда команда ценит полную историю или коммиты значимы сами по себе.
  - Squash — когда PR = одно логическое изменение, особенно много мелких fixup-коммитов; tradeoff: промежуточные коммиты не сохраняются в base.
  - Rebase — когда нужна линейная история и коммиты уже аккуратно организованы.
  - Предупреждение: squash плох для long-running веток (повторные конфликты, уже смерженные коммиты всплывают в новых PR).
- **Что цитировать:** таблицу «Strategy / Result / Choose when», диаграммы squash vs merge commit.

## 2. GitHub Docs — Managing the automatic deletion of branches

- **URL:** https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches
- **Тип:** официальная документация
- **Выжимка:**
  - Настройка: **Settings → General → Pull Requests → Automatically delete head branches** (нужны admin-права).
  - Работает для head-веток после merge PR.
  - Rulesets / branch protection могут блокировать автоудаление.
- **Точная настройка для урока:** включить чекбокс `Automatically delete head branches` в каждом учебном репозитории; показать скриншот + кнопку `Delete branch` вручную.
- **Что цитировать:** путь в UI + условие про admin-права и rulesets.

## 3. GitHub Docs — Deleting and restoring branches in a pull request

- **URL:** https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/deleting-and-restoring-branches-in-a-pull-request
- **Тип:** официальная документация
- **Выжимка:**
  - Удалить ветку можно только если PR merged/closed и нет других открытых PR на эту ветку.
  - Шаги: Repo → **Pull requests → Closed** → открыть PR → **Delete branch** внизу страницы.
  - Восстановление: та же страница → **Restore branch** (для head-ветки закрытого PR).
  - GitHub сам переназначает base у открытых PR, если их base-ветка была удалена.
- **Что цитировать:** шаги Delete/Restore branch, ограничение «нет открытых PR».

## 4. GitLab Docs — Merge methods

- **URL:** https://docs.gitlab.com/ee/user/project/merge_requests/methods/
- **Тип:** официальная документация (для сравнения с GitHub)
- **Выжимка:**
  - Три метода: **Merge commit** (`git merge --no-ff`), **Merge commit with semi-linear history** (merge только если возможен fast-forward, иначе rebase), **Fast-forward merge** (`--ff-only`).
  - Настройка: **Settings → Merge requests → Merge method** + опция **Squash commits when merging**: Do not allow / Allow / Encourage / Require.
  - Squash в GitLab может давать *два* коммита (squash + merge commit), если метод = Merge commit без FF.
  - Есть **Automatic rebase before merge** для semi-linear/FF методов.
- **Что цитировать:** четыре уровня squash-политики (Do not allow → Require) как пример командного стандарта.

## 5. GitLab Docs — Squash and merge (+ long-running branches)

- **URL:** https://docs.gitlab.com/ee/user/project/merge_requests/squash_and_merge/
- **Тип:** официальная документация
- **Выжимка:**
  - Squash: мелкие коммиты → один осмысленный; проще revert целиком; base-история чистая, но SHA новые, оригиналы остаются на feature-ветке.
  - Метаданные squash-коммита: message / author (автор MR) / committer (кто нажал merge).
  - **Не squash long-running ветки:** история расходится, следующий MR показывает уже смерженные коммиты + warning «behind target»; лечится rebase/merge target обратно.
- **Что цитировать:** раздел Long-running branch behavior — лучший официальный источник запрета squash для долгоживущих веток.

## 6. git-scm — git-branch (справочник, включает `--delete-merged`)

- **URL:** https://git-scm.com/docs/git-branch
- **Тип:** официальная справочная документация git
- **Выжимка:**
  - Классика: `git branch --merged [<commit>]` — только список (подразумевает `--list`), по умолчанию `HEAD`; `git branch -d` — безопасное удаление, `-D` — принудительное.
  - **Новое:** `git branch [--dry-run] (--delete-merged <pattern>)... [<branch-pattern>…]` — массовое удаление локальных веток, чей tip достижим из их настроенного upstream.
  - Паттерн может быть ref (`origin/main`), remote (`origin` = ветка, на которую указывает `origin/HEAD`) или glob (`origin/*`); можно повторять флаг; второй позиционный аргумент ограничивает кандидатов (напр. `topic-*`).
  - Защита от удаления: upstream не существует; ветка checkout в любом worktree; неоднозначный push-конфиг (не отличить от «только что после pull»); ветка — локальный upstream для неудаляемой ветки; `branch.<name>.deleteMerged = false`.
  - `--dry-run` — показать, что будет удалено, ничего не трогая.
- **Точные команды:**
  ```bash
  git branch --delete-merged 'origin/*' 'topic-*' --dry-run
  git branch --delete-merged origin
  git config branch.<name>.deleteMerged false   # защитить ветку от bulk-чистки
  ```
- **Что цитировать:** блок `--delete-merged <pattern>` + список условий «A branch is not deleted when».

## 7. GitHub Blog — Highlights from Git 2.56 (Elijah Newren, 28.09.2026)

- **URL:** https://github.blog/open-source/git/highlights-from-git-2-56/
- **Тип:** авторитетный обзор релиза от GitHub
- **Выжимка:**
  - Релиз **Git 2.56.0 (28.09.2026)**, 104+ контрибьютора.
  - Пример из блога: `git branch --delete-merged 'origin/*' 'topic-*' --dry-run` — `origin/*` = совпадение по upstream, `topic-*` = фильтр кандидатов, `--dry-run` = предпросмотр.
  - При удалении без `--dry-run` git стирает только ветки с tip, достижимым из matching upstream; worktree-ветки, пропавшие upstream, двусмысленные push-конфиги пропускаются; `branch.<name>.deleteMerged = false` защищает ветку.
  - Рядом в релизе: `git add --resolved`, `git history drop`, `git refs create/update/delete/rename`, `git bisect --reset-when-found`.
- **Что цитировать:** абзац «Cleaning up local topic branches…» + пример команды целиком.

## 8. GitLab Blog — What's new in Git 2.56.0? (Karthik Nayak, 28.09.2026)

- **URL:** https://about.gitlab.com/blog/whats-new-in-git-2-56-0/
- **Тип:** авторитетный обзор релиза от GitLab
- **Выжимка:**
  - Мотивация фичи: старый рецепт `git branch --merged main | grep -v main | xargs git branch --delete` ловит только merged-в-`main`, но **не ловит** ветки, форкнутые от `main` и смерженные в `origin/main`.
  - Новый компаньон-флаг `--forked`: `git branch --forked origin` показывает ветки, чей upstream под `origin` (пример: `feature-a`, `feature-b`).
  - Рабочий флоу: `git branch -vv` → `feature-a [origin/main: behind 1]` = уже смержена → `git branch --delete-merged origin` → `Deleted branch feature-a`.
  - Совет: зависит от tracking-связей; если ветвятся от локальной ветки — смотреть `branch.autoSetupMerge = inherit`.
  - Бонус: анонс графика **Git 3.0 (весна 2027)**: SHA-256 по умолчанию, reftable, Rust обязателен; 2.99 = LTS.
- **Что цитировать:** критику `--merged main | xargs -d` + пример с `behind 1` как признак «можно удалять».

## 9. Git Release Notes — v2.56.0

- **URL:** https://github.com/git/git/blob/v2.56.0/Documentation/RelNotes/2.56.0.adoc
- **Тип:** первичный источник (официальные release notes)
- **Выжимка:**
  - Строка: «The *git branch* command has been taught the *--delete-merged* option to remove local branches that are already merged into their tracked remote-tracking branches.»
  - Рядом: `git branch --contains/--for-each-ref --contains` ускорены через memoized traversal; `git branch -d` теперь сообщает, если ветка занята активным bisect.
- **Что цитировать:** одну строку про `--delete-merged` как доказательство версии и авторства (патчи Harald Nordgren).

## 10. Microsoft Learn — Merge strategies and squash merge (Azure Repos)

- **URL:** https://learn.microsoft.com/en-us/azure/devops/repos/git/merging-with-squash?view=azure-devops
- **Тип:** авторитетный вендор-гайд
- **Выжимка:**
  - Squash = только файловые изменения в одном новом коммите, **без ссылки на topic-ветку**; regular merge = изменения + история.
  - Плюс: линейная история `main` (один коммит на ветку), команда работает в topic-ветках как хочет.
  - **Явная рекомендация: после squash удалять source-ветку**, иначе путаница (нет merge-коммита, связывающего ветку с base).
  - Решение squash-vs-full — командное, осознанное.
- **Что цитировать:** «We recommend that you delete the topic branch…» + диаграмму squash vs regular.

## 11. Lloyd Atkinson — Should You Squash Merge or Merge Commit? (2022)

- **URL:** https://www.lloydatkinson.net/posts/2022/should-you-squash-merge-or-merge-commit/
- **Тип:** независимая экспертная статья (сбалансированная, обе стороны)
- **Выжимка:**
  - Merge commits: история «как было», проще найти ввод бага мелкими коммитами (bisect); минус — шум.
  - Squash: фича/фикс в одном коммите — легче ревью и чтение в будущем; убирает шум (typo-фиксы, забытые файлы); минус — потеря контекста.
  - Выбор зависит от размера команды и использования истории (одиночка vs команда; CI/CD-инструменты, читающие сообщения, напр. CHANGELOG-генераторы).
  - Общий знаменатель: «держать сборку зелёной» важнее выбора стратегии.
- **Что цитировать:** аргументы bisect-vs-шум + критерий «team size & how history is used».

---

## Таблица: squash — когда ДА / когда НЕТ

| Squash ДА ✅ | Squash НЕТ ❌ |
|---|---|
| PR = одно логическое изменение, внутри шум из WIP/typo/fixup-коммитов (GitHub #1, Atkinson #11) | Каждый коммит в PR самодостаточен и значим (фича по шагам, осмысленные сообщения) — бери merge commit (GitHub #1) |
| Короткоживущая feature-ветка, после merge ветка удаляется (Azure #10: обязательно удалять source после squash) | Long-running ветка, с которой продолжат работать — будут фантомные коммиты и повторные конфликты (GitHub #1, GitLab #5) |
| Нужна линейная читаемая история `main`: один коммит = один PR, легко сканировать и revert целиком (GitLab #5) | Нужны гранулярный `git bisect`, поштучный revert, аудит «когда и как вводился баг» (Atkinson #11) |
| Команда зафиксировала политику (GitLab #4: Encourage/Require) и требует чистые сообщения | CI/CD-инструменты завязаны на сообщения каждого коммита (changelog-генераторы) — squash ломает их вход (Atkinson #11) |
| Ветка уже заведена под squash-политику с автоудалением head-веток (GitHub #2) | История должна хранить «как было на самом деле», включая точки merge (merge commit / semi-linear, GitLab #4) |

## Команды и настройки для урока (проверенные)

```bash
# --- классика (работает везде) ---
git branch --merged            # что безопасно удалить (vs HEAD)
git branch --merged main | grep -v '^\*' | grep -v 'main$' | xargs git branch -d
git branch -d feature-x        # безопасное удаление; -D = принудительно
git push origin --delete feature-x   # удалить remote-ветку
git fetch --prune              # подчистить remote-tracking ветки

# --- НОВОЕ: Git 2.56.0+ (28.09.2026) ---
git branch --forked origin             # показать ветки с upstream под origin
git branch -vv                         # behind 1 у origin/main = смержена
git branch --delete-merged 'origin/*' 'topic-*' --dry-run   # предпросмотр
git branch --delete-merged origin      # удалить смерженное в upstream
git config branch.<name>.deleteMerged false  # защитить ветку от чистки

# --- GitHub (UI) ---
# Settings → General → Pull Requests → ☑ Automatically delete head branches
# PR → Closed → Delete branch / Restore branch
```

## Вердикт по `git --delete-merged` (честно)

- **Отдельной команды `git --delete-merged` НЕ существует.** Это **флаг команды `git branch`**: `git branch --delete-merged <pattern>`.
- **Версия:** Git **2.56.0**, релиз **28 сентября 2026** (подтверждено: git-scm справочник показывает последнее изменение manual в 2.56.0; release notes v2.56.0; обзоры GitHub Blog и GitLab Blog от 28.09.2026).
- **Автор патча:** Harald Nordgren (компаньон-флаг `--forked` — часть той же серии).
- **Для урока:** требовать git ≥ 2.56 для демо нового флага; для остальных — классический рецепт `--merged | xargs -d` + `fetch --prune` + автоудаление веток в GitHub.
