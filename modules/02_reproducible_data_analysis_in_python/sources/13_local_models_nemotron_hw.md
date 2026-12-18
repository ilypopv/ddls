# Локальные модели: NVIDIA Nemotron 3.5 Lightning + требования Ollama к железу

> Источники ниже — только проверенные через webfetch URL. Без выдумок.
> Дата проверки: 2026-10-09.

## 1. Что такое nemotron-3.5-lightning

### 1.1 Ollama Library — nemotron-3.5-lightning (тип: каталог моделей)
- URL: https://ollama.com/library/nemotron-3.5-lightning
- Выжимка:
  - Открытая MoE-модель NVIDIA: **30B всего параметров, 3B активных** на токен («execution layer of always-on agents»).
  - Тег по умолчанию `latest` / `30b`: **~25 GB**, контекстное окно **1M**.
  - MLX-вариант для Apple Silicon `30b-mlx`: **~23 GB**, контекст **256K**.
  - Заявлено: **до 4x throughput** и **−30% времени выполнения задач** vs открытые модели похожего размера.

### 1.2 Теги и квантования (тип: каталог моделей)
- URL: https://ollama.com/library/nemotron-3.5-lightning/tags
- Выжимка (все проверены на странице тегов):
  - `30b-a3b-q4_K_M` — 25 GB, 1M контекст (дефолтный квант).
  - `30b-a3b-q8_0` — 35 GB, 1M.
  - `30b-a3b-bf16` — 66 GB, 1M.
  - `30b-a3b-mlx` / `30b-a3b-nvfp4` — 23 GB, 256K (Apple Silicon).
  - `30b-a3b-mxfp8` — 34 GB, 256K; `30b-a3b-mlx-bf16` — 66 GB, 256K.

### 1.3 Ollama Blog — NVIDIA Nemotron 3.5 Lightning (тип: анонс/гайд)
- URL: https://ollama.com/blog/nemotron-3-5-lightning
- Выжимка:
  - Гибридная MoE-архитектура, 30B total / 3B active; контекст до 1M — запас под длинные истории инструментов в многошаговых агентах.
  - Ускорение инференса: speculative decoding через multi-token prediction (MTP), DFlash / DSpark — до 4x throughput.
  - Запуск: `ollama run nemotron-3.5-lightning`; для Apple Silicon — `nemotron-3.5-lightning:30b-mlx`; плюс `ollama launch claude|opencode|openclaw|hermes --model nemotron-3.5-lightning`.
  - Кейсы: персональные ассистенты, coding sub-agents, security operations, локальный tier + облако.

### 1.4 NVIDIA Technical Blog (тип: первоисточник вендора)
- URL: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-lightning-delivers-fast-accurate-specialized-task-execution-for-long-running-agents/
- Выжимка:
  - «Lightning» = исполнение (execution layer): роутер MoE шлёт каждый токен лишь нескольким экспертам — цена маленькой модели при ёмкости большой.
  - Скорость без потери точности: MTP-pretraining + MTP-boosting фаза, два draft-варианта DSpark (DGX Spark / низкая конкурентность) и DFlash (до 15x на Blackwell, мерять под свою нагрузку); квант NVFP4 + BF16 чекпоинты (ядра под Blackwell/Hopper/Ampere).
  - Локально: DGX Spark, GeForce RTX 5090, Jetson; инструменты: LM Studio, llama.cpp, Ollama, Unsloth.
  - Кастомизация: веса/данные/рецепты под OpenMDW-1.1; LoRA/SFT (NeMo Automodel, Megatron Bridge), RL (NeMo RL/Gym); маршрутизация «план — вверх к frontier, исполнение — вниз к Lightning» (NeMo Switchyard).

## 2. Требования Ollama к железу (общее правило)

### 2.1 Hostinger — Ollama GPU requirements (тип: гайд с бенчмарком)
- URL: https://www.hostinger.com/tutorials/ollama-gpu-requirements/
- Выжимка (Q4_K_M, контекст 8K, один запрос):
  - 1B–4B: ~3–4 GB VRAM; 7B–8B: ~6–7 GB; 70B: ~47–52 GB.
  - Файлы: Llama 3.2 3B ~2 GB; Llama 3.1 8B Q4_K_M ~4.9 GB (Q6_K ~6.6, Q8_0 ~8.5); Qwen3 32B ~20 GB; Llama 3.3 70B ~43 GB.
  - Контекст: дефолт Ollama по VRAM — <24 GB → 4K; 24–48 GB → 32K; 48 GB+ → 256K. Подъём 8B-модели с 2K до 32K: ~5–6 → ~9–10 GB.
  - Бенчмарк Llama 3.1 8B Q4_K_M (RTX 4090): CPU ~8.4 tok/s → GPU ~22.5 tok/s (**~2.7x**).
  - Диагностика: `ollama ps` (колонка PROCESSOR: 100% GPU vs CPU/GPU-сплит = не влезло в VRAM), `nvidia-smi`.

### 2.2 LumaDock — Ollama hardware requirements (тип: гайд с таблицей)
- URL: https://lumadock.com/tutorials/ollama-hardware-requirements
- Выжимка:
  - Правило **~0.6 GB на 1B параметров** (Q4-квант) + оверхед на KV-cache контекста и рантайм.
  - Якоря из библиотеки (авг. 2026): deepseek-r1:7b 4.7 GB; 14b 9.0 GB; 32b 20 GB; 70b 43 GB.
  - CPU-only: 3B отзывчив; 7–8B — однозначные/низкие десятки tok/s; 14B заметно ждёт; 27B+ на CPU — только терпение. Важен AVX2 (есть у всех Intel/AMD последнего десятилетия); генерация упирается в bandwidth памяти, а не в ядра (быстрый DDR5 + 8 ядер бьёт 16 ядер на медленном DDR4).
  - VRAM-лестница: 8 GB → 7–8B; 16 GB → 13–14B; 24 GB → 27–32B; 48 GB+ → 70B.

### 2.3 Ollama Docs — Hardware support (тип: официальная документация)
- URL: https://docs.ollama.com/gpu
- Выжимка:
  - NVIDIA: compute capability 5.0+, драйвер ≥550 (для 5.0–6.2 нужен ≥570). Поддержаны GTX/RTX, A100/H100/H200, RTX 50xx, RTX PRO Blackwell, DGX Spark (GB10).
  - AMD: ROCm v7 (Linux — RX 9000/7000/6000, PRO W, Ryzen AI, Instinct MI100–MI350X; Windows — уже: RX 7600–7900 + PRO W).
  - Apple: ускорение через Metal, без отдельного драйвера.
  - Vulkan (Windows/Linux): Intel и старые AMD вне ROCm-списка; медленнее CUDA/ROCm, но быстрее CPU-only. Выбор GPU: `CUDA_VISIBLE_DEVICES` / `ROCR_VISIBLE_DEVICES` / `GGML_VK_VISIBLE_DEVICES`.

## 3. OpenCommit: предостережение про ignore (подтверждено)

### 3.1 OpenCommit README — Ignore files (тип: официальная документация)
- URL: https://github.com/di-sukharev/opencommit/blob/master/README.md
- Выжимка (дословно из раздела «Ignore files»):
  - Поддержаны локальный `.opencommitignore` (корень проекта) и глобальный `~/.opencommitignore` (gitignore-синтаксис; локальные правила применяются после глобальных).
  - Цитата: «This helps prevent opencommit from uploading artifacts and large files. **By default, opencommit ignores files matching: `*-lock.*` and `*.lock`**».
  - Вывод для урока: lock-файлы в AI-промпт не уходят по дефолту; но **огромные `.ipynb`-outputs / артефакты надо игнорить вручную** через `.opencommitignore` (пример: `*.ipynb` с outputs, `docs/generated/`, `*.generated.ts`), иначе дифф забьёт лимит `OCO_TOKENS_MAX_INPUT` (дефолт 4096) и утечёт в API.

## 4. Сводная таблица для урока (Q4_K_M, дефолтный контекст)

| Класс модели | Пример (Ollama) | Диск (скачивание) | RAM минимум (CPU-only) | RAM/VRAM комфорт | Intel/AMD (дискретная VRAM) | Apple M (unified memory) |
|---|---|---|---|---|---|---|
| ~4B | llama3.2:3b, qwen3:4b | ~2–2.6 GB | 8 GB RAM | 8–16 GB | Любая iGPU/CPU с AVX2; 4–6 GB VRAM | Любой M, летает даже на 8 GB |
| ~8B | llama3.1:8b, qwen3:8b, mistral | ~4.9–5.2 GB | 16 GB RAM (медленно, ~8 tok/s) | 16 GB RAM + 8 GB VRAM | RTX 3060 12 GB / RX 7600 8 GB — 100% GPU | M1/M2 16 GB — ок; быстрее на M3/M4 |
| 27–35B (вкл. nemotron-3.5-lightning) | nemotron-3.5-lightning:30b-a3b-q4_K_M (25 GB), qwen3:32b (~20 GB), gemma3:27b (~17 GB) | ~17–25 GB | 32 GB RAM (CPU-only — очень медленно) | 32–64 GB RAM или 24 GB VRAM | RTX 3090/4090 24 GB (короткий контекст); 48 GB — с запасом | Только M с ≥32 GB unified (тег `30b-mlx`, 23 GB, контекст 256K); на 16 GB — не запускать |
| Замечание про nemotron | `q8_0` — 35 GB; `bf16` — 66 GB | +10–40 GB к Q4 | bf16 только на сервере 64 GB+ | NVFP4/MXFP8-варианты — под Blackwell/DGX Spark | `ollama ps` должен показать 100% GPU, иначе — CPU/GPU-сплит и обвал скорости | MLX-вариант — дефолт для Apple Silicon |

Правила чтения таблицы:
- Диск: закладывай **2x от размера моделей** (pull качает слои до замены старой версии).
- Контекст nemotron 1M — теоретический максимум; фактический `num_ctx` режет Ollama по VRAM (<24 GB → 4K; 24–48 GB → 32K; 48 GB+ → 256K). Длинный контекст = +GB к VRAM поверх весов.
- Скорость: GPU даёт ~2–3x к CPU на 8B; у nemotron + до 4x за счёт MTP-speculative decoding (DSpark/DFlash).
