# Task3 — Технический радар (таблица)

## Хранилища и данные
| Технология                | Статус          |
|---------------------------|-----------------|
| MS SQL Server 2008 (DWH)  | Hold (выводим)  |
| PostgreSQL                | Adopt (активно) |
| Object Storage (S3/MinIO) | Adopt (активно) |
| Apache Iceberg            | Adopt (активно) |
| Delta Lake                | Assess (изучаем)|
| ClickHouse                | Adopt (активно) |

## Интеграции и транспорт
| Технология              | Статус          |
|-------------------------|-----------------|
| Apache Camel (ESB)      | Hold (выводим)  |
| Apache Kafka / Redpanda | Adopt (активно) |
| Debezium (CDC)          | Adopt (активно) |
| NATS / RabbitMQ         | Assess (изучаем)|

## Обработка и трансформации
| Технология             | Статус          |
|------------------------|-----------------|
| Бизнес-логика в DWH    | Hold (выводим)  |
| Apache Spark           | Adopt (активно) |
| Apache Flink           | Trial (пробуем) |
| Trino                  | Trial (пробуем) |
| dbt (models & metrics) | Trial (пробуем) |

## Аналитика и BI
| Технология          | Статус          |
|---------------------|-----------------|
| Power BI            | Adopt (активно) |
| Superset / Metabase | Trial (пробуем) |
| Excel               | Hold (выводим)  |

## Языки и фреймворки
| Технология                | Статус          |
|---------------------------|-----------------|
| Power Builder (legacy UI) | Hold (выводим)  |
| Go / Java                 | Adopt (активно) |
| Python                    | Adopt (активно) |
| React                     | Adopt (активно) |
| Rust                      | Assess (изучаем)|

## AI/ML
| Технология          | Статус          |
|---------------------|-----------------|
| Python ML-сервисы   | Adopt (активно) |
| MLflow              | Trial (пробуем) |
| Feast (Feature Store)| Trial (пробуем)|
| TensorFlow Serving  | Assess (изучаем)|

## Управление и безопасность
| Технология                  | Статус          |
|-----------------------------|-----------------|
| ACL в DWH                   | Hold (выводим)  |
| Keycloak / Active Directory | Adopt (активно) |
| 152-ФЗ (персональные данные)| Adopt (активно) |
| OpenMetadata / Amundsen     | Adopt (активно) |
| Great Expectations (DQ)     | Adopt (активно) |
| Collibra                    | Hold (выводим)  |

## Мониторинг и Observability
| Технология                           | Статус          |
|--------------------------------------|-----------------|
| Скрипты и локальные логи             | Hold (выводим)  |
| Prometheus + Grafana                 | Adopt (активно) |
| ELK (Elasticsearch, Logstash, Kibana)| Adopt (активно) |
| OpenTelemetry                        | Adopt (активно) |
| Splunk                               | Assess (изучаем)|
