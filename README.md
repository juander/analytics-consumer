# analytics-consumer

Consumidor de eventos que alimenta o banco analítico do FitCore, um sistema acadêmico de gestão de academias feito em equipe.

[English](README.en.md)

## Problema

Os painéis precisam de dados de alunos, funcionários e finanças sem consultar o banco transacional. O serviço lê eventos do RabbitMQ e os consolida em um PostgreSQL separado.

## Como rodar

Com Docker Compose, a partir do repositório [infra](https://github.com/juander/infra), clonado ao lado deste em uma pasta `analytics-consumer`. O `.env` do Compose não é versionado e precisa definir `QUEUES` com as filas a consumir.

```bash
docker compose --profile core --profile analytics up --build analytics-consumer
```

Sem Docker: Python 3.11, RabbitMQ e PostgreSQL na porta 5432. Variáveis: `RABBITMQ_*`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` e `QUEUES` (há uma lista padrão no código).

```bash
pip install -r requirements.txt
python analytics_consumer.py
```

Se a tabela `profit` estiver vazia, o serviço a preenche com dados sintéticos de 24 meses. Para desligar: `AUTO_POPULATE_PROFIT=false`.

## Decisões técnicas

- Banco analítico separado, com tabelas de alunos, funcionários e resultado mensal.
- Receitas e despesas são somadas por mês no momento em que o evento chega.
- O serviço cria as próprias tabelas e tenta conectar ao RabbitMQ dez vezes antes de encerrar.

## Limites conhecidos

- As mensagens são confirmadas antes do processamento (`auto_ack`): se houver erro, o evento se perde.
- Não há controle de duplicidade nos eventos financeiros: uma mensagem repetida é somada de novo.
- A lista padrão de filas não inclui as de mudança de plano e situação de aluno nem a de mudança de cargo.
- O evento de assinatura de plano consulta um endereço fixo em `localhost`, o que não funciona dentro do contêiner.
- Não há testes automatizados.

## Stack

Python 3.11, pika, psycopg2, PostgreSQL, RabbitMQ, Docker.

## Autoria

Projeto acadêmico em equipe (FitCore, 2025). Os commits deste repositório são de Juan Henrique Aguiar Paes.
