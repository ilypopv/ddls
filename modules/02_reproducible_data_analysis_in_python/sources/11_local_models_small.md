# Источники: маленькая локальная модель gemma4:e4b для opencommit (урок 2)

Все URL ниже реально проверены через webfetch 09.10.2026. Модель `gemma4:e4b` существует
в официальном каталоге Ollama — fallback на gemma3 не понадобился.

---

## 1. Ollama Library — gemma4:e4b (карточка модели)

- **Название:** gemma4:e4b — Edge-модель Google DeepMind в каталоге Ollama
- **URL:** https://ollama.com/library/gemma4:e4b
- **Тип:** Первоклассный источник — официальная карточка модели (скачивание, квантование, запуск)
- **Выжимка:**
  - «E» = effective parameters: **4.5B effective (8B с эмбеддингами)**, 42 слоя, sliding window 512. Edge-вариант «для ноутбуков и on-device».
  - Два бэкенда на выбор: **llamacpp 6.6 GB** (веса 7.52B, **Q4_K_M 5.5 GB** + CLIP-проектор 478M BF16 ~1 GB + draft 78M) и **MLX 9.5 GB** (только Apple Silicon). Запуск: `ollama run gemma4:e4b`.
  - Мультимодальная (текст + image + audio на вход, текст на выход), лицензия **Apache 2.0**.
  - Контекст: **128K токенов** (заявленный максимум архитектуры).
  - Sampling-дефолты: `temperature=1.0, top_p=0.95, top_k=64`.

## 2. Ollama Library — gemma4 (семейство, таблица размеров)

- **Название:** gemma4 — страница семейства (e2b / e4b / 12b / 26b / 31b)
- **URL:** https://ollama.com/library/gemma4
- **Тип:** Первоклассный источник — официальная сводка размеров и контекстов
- **Выжимка:**
  - Линейка и вес на диске: `e2b` 4.6–7.5 GB / **e4b 6.6–9.5 GB** / `12b` 7.7–8.0 GB / `26b` 16–19 GB / `31b` 19–20 GB.
  - Контекст: e2b/e4b — **128K**, 12b/26b/31b — **256K**.
  - Дефолт `ollama pull gemma4` тянет e4b-вариант — то, что рекомендуем студентам для opencommit.
  - E4B заметно сильнее предшественника: LiveCodeBench v6 **52.0%** против 29.1% у Gemma 3 27B (таблица бенчмарков на странице).

## 3. Google AI for Developers — Run Gemma with Ollama (официальный гайд)

- **Название:** Run Gemma with Ollama — установка и `pull`/`run`
- **URL:** https://ai.google.dev/gemma/docs/integrations/ollama
- **Тип:** Первоклассный источник — документация автора модели (Google)
- **Выжимка:**
  - Установка: скачать с https://ollama.com/download, проверка `ollama --version`.
  - Модели в Ollama нет по умолчанию: `ollama pull gemma4`, наличие — `ollama list`; теги `gemma4:e2b`, `gemma4:e4b`, `gemma4:26b`, `gemma4:31b`.
  - Генерация: `ollama run gemma4 "roses are red"` или локальный сервис `curl http://localhost:11434/api/generate -d '{"model": "gemma4", "prompt": "..."}'`.
  - Пояснение квантования одной строкой для студентов: веса урезаны до GGUF — чуть ниже качество, зато работает на ноутбуке без GPU.

## 4. Ollama Docs — Quickstart (pull / run / память)

- **Название:** Ollama Docs — Quickstart
- **URL:** https://docs.ollama.com/quickstart
- **Тип:** Первоклассный источник — официальная документация
- **Выжимка:**
  - Минимум команд: `ollama pull gemma4:e2b`, чат `ollama run gemma4:e2b` (выход `/bye`); на Linux при нужде `ollama serve`.
  - Ориентир по памяти (на примере e2b ~7.2 GB): рекомендуют **8 GB свободной VRAM или unified memory на Mac**; большее окно контекста = больше памяти; при нехватке VRAM Ollama уйдёт в системную RAM — медленнее.
  - Локальные запросы без ключа: `curl http://localhost:11434/api/chat -d '{"model": "...", ...}'`; кодинг-агенты: `ollama launch opencode`.

---

### Таблица требований (только проверенное + честные оценки)

> Ollama не публикует официальную таблицу «модель → RAM». Колонки «RAM» ниже — оценка:
> вес на диске (проверено) + запас под KV-cache и ОС (~1–2 GB при коротком diff'е).
> При большом `num_ctx` потребление растёт — это подтверждено Quickstart («larger context windows need more memory»).

| Модель | Вес на диске (проверено) | RAM минимум | RAM комфорт | CPU (Intel/AMD, без GPU) | Apple M (unified memory) | Контекст window |
|---|---|---|---|---|---|---|
| `gemma4:e4b` (llamacpp, Q4_K_M) | 6.6 GB | ~8 GB своб. | 16 GB | Работает на CPU, токены/сек однозначные–низкие двузначные; для коротких commit-diff'ов терпимо | 8 GB — впритык (закрыть браузер), 16 GB — комфорт; MLX-сборка 9.5 GB быстрее через GPU | 128K max; факт. окно задаёт `num_ctx`, проверить: `ollama show gemma4:e4b` |
| `gemma4:e2b` (запасной, если e4b тормозит) | 4.6–7.5 GB | ~8 GB своб. (по Quickstart) | 8–16 GB | Быстрее e4b на слабом CPU | Комфорт даже на 8 GB | 128K max |

### Почему большой diff — плохая идея (формулировка для студентов, 3 строки)

- opencommit отправляет в модель **только staged diff**. Обычный diff — сотни/пару тысяч токенов, это доли процента от 128K: быстро и качественно.
- Ноутбук `.ipynb` — это JSON с outputs и base64-картинками, а `uv.lock` — тысячи строк пинов: diff на десятки тысяч токенов считается медленно, забивает окно и **размывает саммари** (модель «теряет» суть среди шума).
- Правило урока: большие/мусорные файлы — не в коммит одним куском (дробить `git add -p`, держать `.opencommitignore`, lock-файлы коммитить отдельно с однострочным сообщением без AI).

### Готовая шпаргалка для урока (только проверенное)

```bash
ollama pull gemma4:e4b
ollama run gemma4:e4b        # проверка, выход: /bye
ollama list                  # модель на месте
oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='gemma4:e4b'
git add <files...> && oco
```
