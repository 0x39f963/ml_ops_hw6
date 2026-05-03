# HomeWork 6 ML Ops Новиков Иван

**состав репозитория :**

1. notebook: [HW6_Async_НовиковИван.ipynb](./HW6_Async_%D0%9D%D0%BE%D0%B2%D0%B8%D0%BA%D0%BE%D0%B2%D0%98%D0%B2%D0%B0%D0%BD.ipynb)
2. RabbitMQ compose: [docker-compose.rabbitmq.yml](./docker-compose.rabbitmq.yml)
3. AsyncAPI contract: [async.yaml](./async.yaml)

---

## # TODO: LOOK: коротко что сделано

| задание | кратк описание | ссылка |
|---|---|---|
| 0. RabbitMQ в Docker | поднял брокер `rabbitmq:3.13-management`, healthcheck = `healthy` | [docker-compose.rabbitmq.yml](./docker-compose.rabbitmq.yml), notebook |
| 1. нужна ли асинхронность | оценил старый CV-пайплайн из HW5, получилось примерно `13.67s -> 2.35s` | notebook |
| 2. брокер + AsyncAPI | выбрал RabbitMQ и описал AMQP-контракт для `gray -> faces -> mosaic` | [async.yaml](./async.yaml) |
| 3. загрузка модели | сделал lazy loading для `cointegrated/rubert-tiny2`, быстрый режим через `local_hash_encoder` | notebook |
| 4. batch inference | отправил `70` сообщений, worker собрал batch-и `64 + 6` | notebook |
| 5. online inference | схема `request queue -> worker -> response queue`, проверено `3` запроса / `3` ответа | notebook |
| 6. Docker/RabbitMQ контроль | вывел `docker ps`, логи контейнера, список очередей и файлы-артефакты | notebook |

---

## Что внутри notebook

### 0. RabbitMQ

В начале поднимаю контейнер:

```bash
docker compose -f docker-compose.rabbitmq.yml up -d
```

В ноутбуке проверил:

- контейнер: `hw6-rabbitmq-novikov`
- image: `rabbitmq:3.13-management`
- healthcheck: `healthy`
- AMQP порт: `5672`
- management UI: `http://127.0.0.1:15672`
- login/password: `guest/guest`

---

### 1. Оценка асинхронной обработки

Беру пайплайн из прошлого ДЗ по blur/mosaic лиц:

`frame -> gray -> detect_faces -> apply_mosaic_effect -> write frame`

**Вывод:**

- `sync` оценка: `13.67s`
- RabbitMQ pipeline + workers: `2.35s`
- speedup: `~5.81x`
- главный тормоз - `detect_faces`, туда логично ставить несколько worker-ов

т.е. очередь тут реально просится, особенно если видео длиннее

---

### 2. AsyncAPI + RabbitMQ

Сделал файл [async.yaml](./async.yaml).

В нем описаны каналы:

1. `frame.gray.requested`
2. `frame.faces.detected`
3. `frame.mosaic.completed`

И операции:

- `convertFrameToGray`
- `detectFaces`
- `applyMosaic`

**Итого:** схема такая: одна стадия пишет событие в RabbitMQ -> другая стадия забирает и кладет следующий результат.

---

### 3. Lazy loading модели

Для модели выбрал lazy pattern:

1. при старте worker-а модель еще не грузится
2. первый inference вызывает `load()`
3. дальше тот же backend переиспользуется

В обычном запуске стоит легкий `local_hash_encoder`, чтобы домашка не зависела от долгой установки `torch/transformers`.

Если хочется прям HuggingFace:

```bash
LOAD_RUBERT_REAL=1
```

Тогда используется `cointegrated/rubert-tiny2`.

---

### 4. Batch inference через RabbitMQ

Условие из задания:

`len(buffer) >= 64 or timeout_reached(30)`

Что получилось:

- отправил в очередь `70` текстовых сообщений
- worker забрал их из RabbitMQ
- первый batch: `64`, причина `size`
- второй batch: `6`, причина `end_of_stream`
- размер вектора: `16`
- ответы записаны в `q.ml.batch.responses`

**Вывод:** batching работает, сообщения не обрабатываются по одному когда можно собрать пачку.

---

### 5. Online inference через RabbitMQ

Схема:

`client -> q.ml.inference.requests -> worker -> q.ml.inference.responses -> client`

Проверка в notebook:

- request-ов: `3`
- response-ов: `3`
- backend: `local_hash_encoder`
- `vector_dim = 16`
- `ok = True`

Для учебного примера норм. Для прода дальше нужны retry / DLQ / latency metrics / idempotency key.

---

## Как запустить локально

```bash
cd DP/HW_6_MLOPS_NovikovIvan
docker compose -f docker-compose.rabbitmq.yml up -d
jupyter notebook "HW6_Async_НовиковИван.ipynb"
```

Если окружение совсем пустое, нужны примерно такие пакеты:

```bash
pip install numpy pandas requests pyyaml jupyter
```

`transformers/torch` не обязательны, т.к. в notebook есть быстрый учебный fallback.

---

## Структура repo

```text
.
├── HW6_Async_НовиковИван.ipynb
├── README.md
├── async.yaml
└── docker-compose.rabbitmq.yml
```

---

## Итоговый вывод

1. RabbitMQ поднят в Docker и проверен через healthcheck
2. AsyncAPI-контракт для CV-пайплайна лежит в `async.yaml`
3. цепочка `gray -> faces -> mosaic` прогнана через очереди
4. lazy loading модели сделан, чтобы worker не грузил модель заранее
5. batch inference работает: `70` сообщений -> `64 + 6`
6. online inference работает: `3` запроса -> `3` ответа
7. все основные результаты лежат в notebook

**Итого:** получилась рабочая учебная схема с broker / queues / message contracts / worker-логикой. Не прям production, но база для него уже понятная.
