# Sources: Real-World Life Sciences Case Studies (когда анализ не воспроизвёлся)

> Тема: reproducible data analysis in Python — Real-World Life Sciences Case Study:
> сценарии, где второй ревьювер / вторая лаборатория не смогла воспроизвести анализ.
> Все URL ниже проверены через webfetch (контент реально открывается).
> Дата сбора: 2026-10-09.

---

## 1. Nature survey: «1,500 scientists lift the lid on reproducibility» (Baker, 2016)

- **URL:** https://www.nature.com/articles/533452a
- **Тип:** journal news feature (Nature 533, 452–454, doi:10.1038/533452a)
- **Выжимка:**
  - Что случилось: опрос 1576 учёных Nature — >70% не смогли воспроизвести чужие эксперименты, >50% — даже свои собственные; 52% признали «кризис воспроизводимости».
  - Почему не воспроизвелось: давление «publish or perish» и selective reporting (>60% респондентов), слабая статистика/дизайн, недоступность raw data + кода, «протоколы разъехались» после ухода сотрудников из лаборатории.
  - Какой project-structure фикс предотвратил бы: версионированный `data/raw → data/processed` конвейер + `uv.lock` + скрипты вместо ручных шагов; правило «второй человек в лаборатории прогоняет анализ с нуля» до отправки в журнал.
- **Цитировать:** цифры 70% / 50% / 52%; топ-причины (pressure to publish, selective reporting); топ-меры (robust design, better statistics, mentorship — ~90% поддержки); сырые данные опроса на Figshare (doi:10.6084/m9.figshare.3394951.v1).

## 2. Amgen: «Raise standards for preclinical cancer research» (Begley & Ellis, 2012)

- **URL:** https://www.nature.com/articles/483531a
- **Тип:** journal comment (Nature 483, 531–533, doi:10.1038/483531a)
- **Выжимка:**
  - Что случилось: отдел гематологии/онкологии Amgen 10 лет перепроверял 53 «landmark» preclinical-статьи перед запуском drug-development программ — подтвердились только 6 (11%).
  - Почему не воспроизвелось: cherry-picked данные (показан один Western blot вместо всего датасета), отсутствие blinding и контролей, одна клеточная линия вместо панели, реагенты без валидации; невоспроизводимые статьи порождали сотни вторичных публикаций и даже клинические испытания.
  - Какой project-structure фикс предотвратил бы: полный датасет в репозитории (все реплики, включая «неудобные»), скрипты анализа с сидами и версиями пакетов, независимый повтор ключевого эксперимента вторым сотрудником, публикация negative data.
- **Цитировать:** «6 of 53 (11%) confirmed»; Box 1 recommendations (negative data, blinding, validated reagents, entire dataset); фраза «Some non-reproducible preclinical papers had spawned an entire field».

## 3. Bayer: «Believe it or not» (Prinz, Schlange & Asadullah, 2011)

- **URL:** https://www.nature.com/articles/nrd3439-c1
- **Тип:** journal correspondence (Nature Reviews Drug Discovery 10, 712, doi:10.1038/nrd3439-c1)
- **Выжимка:**
  - Что случилось: Bayer проанализировал 67 internal target-validation проектов (онкология, women health, cardio): только ~20–25% опубликованных данных полностью сошлись с in-house результатами; ~2/3 проектов задержались или были закрыты.
  - Почему не воспроизвелось: даже побуквенный (1:1) повтор опубликованных протоколов давал расхождения — дело не в смене клеточных линий, а в неполном описании методов, слабой статистике и bias к позитивным результатам; корреляции воспроизводимости с impact factor журнала не нашли.
  - Какой project-structure фикс предотвратил бы: methods-as-code (точные версии протоколов/реагентов/клеточных стоков в `README` + `environment.lock`), пре-регистрация гипотез и критериев успеха, обязательная in-house confirmatory validation до крупных инвестиций.
- **Цитировать:** «only ~20–25% completely in line»; «even a 1:1 reproduction revealed inconsistencies»; «reproducibility did not correlate with journal impact factors».

## 4. Duke microarray scandal: «Forensic bioinformatics» (Baggerly & Coombes, 2009)

- **URL (издатель, abstract):** https://projecteuclid.org/journals/annals-of-applied-statistics/volume-3/issue-4/Deriving-chemosensitivity-from-cell-lines--Forensic-bioinformatics-and-reproducible/10.1214/09-AOAS291.full
- **URL (open-access полный текст):** https://arxiv.org/abs/1010.1092
- **Тип:** journal article (Ann. Appl. Stat. 3(4), 1309–1334, doi:10.1214/09-AOAS291) + arXiv-препринт
- **Выжимка:**
  - Что случилось: сигнатуры chemosensitivity из клеточных линий NCI-60 (Potti et al., Nature Medicine 2006) легли в основу 3 клинических испытаний Duke (~110 пациентов); Baggerly и Coombes из MD Anderson потратили >1500 часов, пытаясь воспроизвести анализ, и нашли серию простых ошибок.
  - Почему не воспроизвелось: off-by-one index errors (гены сдвинуты на строку), перепутанные row/column labels, probe sets с чипа, которого не было в описании методов (U133A vs U133B), недокументированная предобработка; код и промежуточные данные не были доступны — пришлось заниматься «forensic bioinformatics» (выводить методы из сырых данных и отчётов).
  - Какой project-structure фикс предотвратил бы: `data/raw/` (неизменяемый) + скрипты нормализации/маппинга проб с тестами размерности (assert на число генов/образцов), code review матричных индексаций, frozen `sessionInfo()`/lockfile; правило NCI-статистика McShane: «plug the data into that code → get the reported answers back».
- **Цитировать:** термин «forensic bioinformatics»; «the most common errors are simple (e.g., row or column offsets)»; 5 case studies ошибок; вывод «poor documentation can shift from an inconvenience to an active danger».

## 5. Duke: нарратив последствий — «Putting Oncology Patients at Risk» (Carlson, 2012)

- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC3474449/
- **Тип:** review/narrative (Biotechnol Healthc 9(3):17–21, PMCID: PMC3474449, open-access)
- **Выжимка:**
  - Что случилось: полный таймлайн Duke-истории — испытания запущены (2007–2008), NCI отклонил протокол CALGB-30702 (2009), внешний разбор, revelations о CV Potti, остановка испытаний (2010–2011), отзыв статей, иск пациентов, IOM-отчёт «Evolution of Translational Omics» (2012).
  - Почему не воспроизвелось: системный провал, а не только код — обход institutional oversight (Institute for Genome Sciences and Policy вне стандартного контроля), сокрытие отчёта Baggerly от внешних ревьюверов, отсутствие blinded independent validation на отдельных samples, overfitting high-dimensional данных («find things that aren't real»).
  - Какой project-structure фикс предотвратил бы: institutional reproducibility checklist перед human trials (IOM-критерии: discovery → confirmation → validation → clinical utility), независимая валидация на locked test set, аудит-трейл «кто, когда, каким кодом получил сигнатуру».
- **Цитировать:** цитату McShane про code+data («There is computer code… there is data…»); связку Duke → IOM report (274 стр., 2012); уроки TMQF-комитета Duke (bioinformatics support, biostat collaboration, accountability).

## 6. The Turing Way: барьеры и определения воспроизводимости

- **URL (барьеры):** https://book.the-turing-way.org/reproducible-research/overview/overview-barriers/
- **URL (определения):** https://book.the-turing-way.org/reproducible-research/overview/overview-definitions/
- **Тип:** community handbook (open-source, CC-BY)
- **Выжимка:**
  - Что случилось (обобщение кейсов типа Duke/Amgen): культура наказывает открытость — «plead the fifth» (страх показать ошибки), публикационный bias к новизне, shared code судят строже, reproducibility не учитывается при promotion.
  - Почему не воспроизводится: даже «честный» код без pinned environments дрейфует (big data, меняющиеся библиотеки, random seeds без фиксации); «reproducible ≠ correct» — один и тот же неверный ответ можно получать стабильно.
  - Какой project-structure фикс предотвратил бы: Turing Way research compendium — version control + environment (`renv`/containers) + testing + CI + documentation; матрица reproducible (same data, same analysis) / replicable / robust / generalisable как язык для ревью.
- **Цитировать:** таксономию reproducible/replicable/robust/generalisable; список барьеров (plead the fifth, publication bias, held to higher standards, takes time, requires additional skills); тезис «reproducibility is necessary but not sufficient».

## 7. Свежий геномный кейс: версии пакетов меняют выводы scRNA-seq (Rich et al., 2024)

- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11014608/
- **Тип:** preprint (bioRxiv 2024.04.04.588111, PMCID: PMC11014608; peer-reviewed версия — Cell Systems)
- **Выжимка:**
  - Что случилось: стандартный scRNA-seq пайплайн (Seurat v5.0.2 vs Scanpy v1.9.5, defaults, датасет PBMC 10k) дал сильно разные результаты: Jaccard HVG-сетов 0.22, медианный Jaccard SNN-окрестностей 0.11, ARI кластеризации 0.53; версии внутри одного пакета (Seurat v5 vs v4, Scanpy v1.9 vs v1.4, Cell Ranger v7 vs v6) тоже меняют маркерные гены и logFC.
  - Почему не воспроизвелось: разные дефолты HVG-алгоритмов, scaling/clipping, поправки p-value (Bonferroni vs Benjamini–Hochberg), tie-correction в Wilcoxon, подсчёт logFC; Cell Ranger v7 по дефолту считает intron reads, v6 — нет (разные count-матрицы из тех же FASTQ).
  - Какой project-structure фикс предотвратил бы: пинить всё — `uv.lock` + версию reference genome (GRCh37 vs GRCh38) + версию Cell Ranger + версии Seurat/Scanpy; фиксировать random seeds (KNN/Leiden/UMAP); отчёт о чувствительности выводов к версии («robustness check»); масштаб эффекта — разница пакетов ≈ секвенированию <5% ридов.
- **Цитировать:** цифры Jaccard 0.22 (HVG), ARI 0.53 (clustering), Jaccard 0.62 (DE markers); таблицу «equivalent by default / with matched args / incompatible»; вывод «package selection ≈ sequencing <5% of reads».
