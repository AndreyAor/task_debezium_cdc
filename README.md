# Практическая работа 5 — Задание 1

## Что внутри
- `docker-compose.yml` — Kafka, Kafka Connect, PostgreSQL.
- `postgres/custom-config.conf` — PostgreSQL с `wal_level=logical` для Debezium.
- `connectors/debezium-users-orders.json` — конфигурация Debezium Connector только для таблиц `users` и `orders`.
- `sql/schema.sql` — создание таблиц `users` и `orders`.
- `sql/test_data.sql` — тестовые данные.
- `consumer/consumer.py` — Python consumer для чтения CDC-событий из Kafka и вывода в терминал.
- `consumer/requirements.txt` — зависимости Python.

## Компоненты и взаимосвязи
- **PostgreSQL** хранит данные и пишет изменения в WAL.
- **Debezium Connector** в Kafka Connect читает изменения из WAL через CDC.
- **Apache Kafka** хранит события изменений в топиках `customers.public.users` и `customers.public.orders`.
- **Python consumer** читает эти события и выводит их в консоль.

## Запуск
Открой терминал в каталоге задания:

```bash
cd task1_debezium_cdc
```

Убедись, что Debezium PostgreSQL connector уже лежит в `./confluent-hub-components` вместе с другими plugin jars/dirs.

Подними сервисы:

```bash
docker compose up -d
```

Проверь статус:

```bash
docker compose ps
```

## Создание таблиц
Подключись к PostgreSQL:

```bash
docker exec -it postgres psql -h 127.0.0.1 -U postgres-user -d customers
```

Выполни:

```sql
\i /dev/stdin
```

Проще с хоста:

```bash
docker exec -i postgres psql -h 127.0.0.1 -U postgres-user -d customers < sql/schema.sql
```

## Настройка Debezium Connector
Загрузи конфиг:

```bash
curl -X POST -H "Content-Type: application/json" \
  --data @connectors/debezium-users-orders.json \
  http://127.0.0.1:8083/connectors
```

Проверь статус:

```bash
curl http://127.0.0.1:8083/connectors/pg-users-orders-connector/status
```

Ожидается `RUNNING` у connector и task.

## Добавление тестовых данных

```bash
docker exec -i postgres psql -h 127.0.0.1 -U postgres-user -d customers < sql/test_data.sql
```

## Проверка топиков
Список топиков:

```bash
docker exec kafka-0 /opt/bitnami/kafka/bin/kafka-topics.sh \
  --bootstrap-server kafka-0:9092 --list
```

Ожидаются как минимум:
- `customers.public.users`
- `customers.public.orders`

## Чтение данных кодом
Установи зависимости:

```bash
cd consumer
python3 -m pip install -r requirements.txt
```

Запусти consumer:

```bash
python3 consumer.py
```

Он прочитает данные из:
- `customers.public.users`
- `customers.public.orders`

## Проверка работоспособности пошагово
1. `docker compose ps` — все сервисы должны быть `Up`.
2. `SHOW wal_level;` в PostgreSQL должен вернуть `logical`.
3. Коннектор `pg-users-orders-connector` должен быть `RUNNING`.
4. После вставки строк в `users` и `orders` в Kafka должны появиться сообщения.
5. `consumer.py` должен выводить JSON событий в терминал.

## Полезные команды
Проверить WAL-настройки:

```bash
docker exec -it postgres psql -h 127.0.0.1 -U postgres-user -d customers
```

```sql
SHOW wal_level;
SHOW max_wal_senders;
SHOW max_replication_slots;
```

Посмотреть сообщения напрямую через Kafka CLI:

```bash
docker exec kafka-0 /opt/bitnami/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server kafka-0:9092 \
  --topic customers.public.users \
  --from-beginning
```
