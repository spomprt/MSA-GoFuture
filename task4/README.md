# Task 4: ML-платформа и BI-инструменты для GoFuture

## Описание задачи

Создание единой платформы для сбора, обработки и анализа данных для ML-моделей динамического ценообразования, прогнозирования спроса и обнаружения мошенничества.

## Структура проекта

- `01_data_pipeline_architecture.md` - Описание архитектуры пайплайна данных
- `02_ml_platform_integration.md` - Интеграция с ML-платформой
- `03_bi_tools_integration.md` - Интеграция с BI-инструментами
- `04_data_quality_mechanisms.md` - Механизмы обеспечения качества данных
- `c2_data_pipeline_architecture.puml` - C4 диаграмма пайплайна данных

## Основные компоненты

### Источники данных
- Микросервисы GoFuture (Booking, Driver, Payment, Pricing, Analytics, Fraud, Geography)
- Event Bus (Apache Kafka)
- Базы данных микросервисов

### ML-платформа
- Data Lake (Apache Iceberg)
- Feature Store (Feast)
- ML Pipeline (Apache Airflow + MLflow)
- Model Serving (KServe)

### BI-инструменты
- Data Warehouse (ClickHouse)
- BI Dashboard (Apache Superset)
- Real-time Analytics (Apache Druid)

### Качество данных
- Data Validation (Great Expectations)
- Data Lineage (Apache Atlas)
- Data Monitoring (Monte Carlo)
