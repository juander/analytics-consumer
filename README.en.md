# analytics-consumer

Event consumer that feeds the analytics database of FitCore, an academic gym management system built by a team.

[Português](README.md)

## Problem

Dashboards need student, employee and financial data without querying the transactional database. This service reads events from RabbitMQ and consolidates them in a separate PostgreSQL database.

## Running

With Docker Compose, from the [infra](https://github.com/juander/infra) repository, cloned next to this one in a folder named `analytics-consumer`. The Compose `.env` file is not versioned and must set `QUEUES` with the queues to consume.

```bash
docker compose --profile core --profile analytics up --build analytics-consumer
```

Without Docker: Python 3.11, RabbitMQ and PostgreSQL on port 5432. Variables: `RABBITMQ_*`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` and `QUEUES` (the code has a default list).

```bash
pip install -r requirements.txt
python analytics_consumer.py
```

If the `profit` table is empty, the service fills it with 24 months of synthetic data. To turn this off: `AUTO_POPULATE_PROFIT=false`.

## Technical decisions

- Separate analytics database, with tables for students, employees and monthly results.
- Revenue and expenses are added to the monthly total as each event arrives.
- The service creates its own tables and tries to connect to RabbitMQ ten times before exiting.

## Known limitations

- Messages are acknowledged before processing (`auto_ack`): if processing fails, the event is lost.
- Financial events have no duplicate control: a repeated message is added again.
- The default queue list does not include student plan and status changes or employee role changes.
- The plan subscription event calls a hardcoded `localhost` address, which does not work inside the container.
- There are no automated tests.

## Stack

Python 3.11, pika, psycopg2, PostgreSQL, RabbitMQ, Docker.

## Authorship

Academic team project (FitCore, 2025). The commits in this repository are by Juan Henrique Aguiar Paes.
