# Enterprise Event-Driven RAG Knowledge Pipeline

> **Коротко о решении:** Отказоустойчивый промышленный RAG-пайплайн на базе **Event-Driven Architecture** (**.NET 9 + Python / FastAPI + PostgreSQL 16 / pgvector + Redpanda / Kafka + MinIO S3**) с разделением на асинхронный контур инжеста (дедупликация `SHA-256`, идемпотентные `UUID v5` `chunk_id`, Dead Letter Queue) и синхронный контур ретривала (Document-Level ACL, гибридный поиск **BM25 + pgvector** через RRF, Cross-Encoder реранкер, Circuit Breaker с фолбэком на Ollama и трассировка Langfuse).

## Оглавление

1. [В чём суть задачи](#в-чём-суть-задачи)
2. [Архитектура конвейера](#архитектура-конвейера)
3. [Ключевые инженерные механизмы](#ключевые-инженерные-механизмы)
4. [Безопасность и отказоустойчивость](#безопасность-и-отказоустойчивость)
5. [Структура репозитория](#структура-репозитория)
6. [Инструкция по запуску](#инструкция-по-запуску)
7. [Честные ограничения и планы развития](#честные-ограничения-и-планы-развития)

---

## В чём суть задачи

Прототипы RAG («загрузить PDF в векторную БД и вызвать LLM») ломаются при переходе в корпоративный продакшен из-за четырёх проблем:

1. **Блокировка API и дубликаты при загрузке документов.** Парсинг и векторизация тяжёлых файлов не должны блокировать HTTP-потоки, а повторный прогон того же документа не должен плодить копии чанков.
2. **«Слепота» чистого векторного поиска.** Dense-эмбеддинги плохо ищут точные артикулы, номера ГОСТов, коды ошибок и серийные номера — требуется гибрид с лексическим поиском (BM25).
3. **Эффект Lost in the Middle и перерасход токенов.** Передача 50 сырых чанков в LLM ухудшает качество ответа и замедляет генерацию — нужно точное переранжирование до топ-3..5 с расширением родительского контекста.
4. **Безопасность и сбои внешних LLM.** Без Document-Level ACL сотрудник может получить в ответе чужие финансовые документы, без санитайзинга — сработать Indirect Prompt Injection из PDF, а без Circuit Breaker падение внешнего LLM-провайдера «положит» весь сервис.

---

## Архитектура конвейера

```mermaid
flowchart LR
    SRC["Источники данных<br/>(PDF, Word, Excel, Web)"] --> PORTAL[".NET 9 Ingestion Portal<br/>src/KnowledgeService"]
    PORTAL --> BROKER[("Redpanda / Kafka<br/>ingestion.requested<br/>ingestion.dlq")]
    BROKER --> ETL["Async Ingestion Workers<br/>SHA-256 · Semantic Chunking<br/>UUIDv5 Idempotent UPSERT"]
    ETL --> DB[("PostgreSQL 16 + pgvector<br/>Dense Vectors + tsvector BM25")]
    ETL --> S3[("MinIO S3<br/>Оригиналы документов")]

    USER["Клиент / API Gateway"] --> RET["Retrieval & Generation Service"]
    RET --> GUARD["Input Guardrails +<br/>Document-Level ACL"]
    GUARD --> HYB["Hybrid Search (Top-50)<br/>pgvector + BM25 → RRF"]
    HYB --> RERANK["Cross-Encoder Reranker<br/>Top-3..5 + Parent Context"]
    RERANK --> CB["Circuit Breaker<br/>CLOSED / OPEN / HALF_OPEN"]
    CB -->|"Primary"| LLM["External LLM API"]
    CB -->|"Fallback"| OLLAMA["Local Ollama"]
    RET -.->|"trace_id, spans, tokens"| LF["Langfuse Tracing"]
```

---

## Ключевые инженерные механизмы

### 1. Асинхронный идемпотентный инжест (ETL)
- **Очередь и Dead Letter Queue (DLQ):** задачи публикуются в `ingestion.requested`; при временных сбоях выполняется до 3 повторов с экспоненциальным backoff, при фатальной ошибке сообщение уходит в `ingestion.dlq` для аудита.
- **Детерминированные `chunk_id` (100% Idempotency):**
  $$\text{chunk\_id} = \text{UUIDv5}(\text{NAMESPACE},\; \text{source\_id} + \text{chunk\_index} + \text{content\_hash})$$
  Повторная индексация того же документа выполняет `UPSERT` без раздувания дубликатов.
- **Машина состояний документов:** `pending → processing → indexed → failed`, плюс дедупликация по `SHA-256` и семантический чанкинг без разрыва таблиц и блоков кода.

### 2. Гибридный поиск и реранжирование
- **Dense + Sparse (BM25):** косинусный поиск в `pgvector` объединяется с полнотекстовым `tsvector` (русский словарь PostgreSQL) через **Reciprocal Rank Fusion (RRF)**:
  $$\text{RRF}(d) = \sum_{m \in \{\text{vec},\,\text{bm25}\}} \frac{1}{60 + \text{rank}_m(d)}$$
- **Cross-Encoder Reranking:** сужает пул с топ-50 кандидатов до **топ-3..5** и подставляет расширенное окно `parent_text` (Parent-Child Context Expansion), устраняя эффект *Lost in the Middle*.

---

## Безопасность и отказоустойчивость

| Механизм | Где реализовано | Что даёт |
|---|---|---|
| **Circuit Breaker** | [`workers/common/circuit_breaker.py`](workers/common/circuit_breaker.py) | Переходы `CLOSED → OPEN → HALF_OPEN`; мгновенный фолбэк на локальную Ollama при 5xx/таймаутах внешнего LLM API |
| **Document-Level ACL** | `workers/retrieval_service/` | Фильтрация чанков по ролям (`employee`, `management`, `finance`, `admin`) на уровне запроса к векторной БД |
| **Prompt Injection Protection** | Input Guardrails + санитайзер ETL | Блокировка прямых джейлбрейков и экранирование Indirect Prompt Injection внутри загружаемых документов |
| **Observability** | Langfuse / OpenTelemetry формат | Логирование `trace_id`, латентности по спанам (`guardrail`, `hybrid_search`, `rerank`, `llm`), токенов и срабатываний фолбэка |

---

## Структура репозитория

```text
.
├── rag-knowledge-pipeline.sln           # Решение .NET 9
├── docker-compose.yml                   # Инфраструктура: PostgreSQL (pgvector), Redpanda, MinIO
├── db/                                  # SQL-схемы и миграции pgvector / tsvector
├── src/
│   └── KnowledgeService/                # C# (.NET 9) Ingestion Portal и API
└── workers/
    ├── common/                          # Circuit Breaker и общие утилиты
    ├── processing_worker/               # Асинхронный ETL-воркер (async_ingest_worker.py)
    └── retrieval_service/               # Hybrid Search, RRF, Reranker, Tracing (engine.py)
```

---

## Инструкция по запуску

```bash
# 1. Поднятие инфраструктуры (PostgreSQL + pgvector, Redpanda, MinIO)
docker compose up -d

# 2. Запуск .NET 9 Ingestion Portal
cd src/KnowledgeService
dotnet run

# 3. Проверка асинхронного идемпотентного инжеста (ETL)
python workers/processing_worker/async_ingest_worker.py

# 4. Проверка Hybrid Search + Rerank + Langfuse Tracing
python workers/retrieval_service/engine.py

# 5. Проверка Circuit Breaker
python workers/common/circuit_breaker.py
```

---

## Честные ограничения и планы развития

- **Демо-модули воркеров:** часть воркеров в `workers/` предназначена для автономного тестирования контуров ETL / Retrieval / Circuit Breaker; для продакшен-кластера требуется упаковка всех воркеров в отдельные контейнеры с healthcheck и горизонтальным масштабированием по партициям Kafka.
- **Оценка качества ретривала:** в планах добавить автоматический бенчмарк (RAGAS / Recall@K / MRR) на эталонном наборе корпоративных Q&A и CI-прогон интеграционных тестов.
