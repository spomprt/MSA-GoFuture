# Интеграция с BI-инструментами

## Обзор BI-платформы

BI-платформа GoFuture обеспечивает комплексную аналитику данных для поддержки принятия бизнес-решений, мониторинга KPI и операционной аналитики. Платформа интегрирует данные из всех микросервисов и предоставляет интерактивные дашборды для различных ролей пользователей.

## Компоненты BI-платформы

### 1. Data Warehouse (ClickHouse)

**Назначение**: Высокопроизводительное хранение структурированных данных для аналитики

**Преимущества**:
- Колоночное хранение для быстрых аналитических запросов
- Высокая скорость агрегации
- Сжатие данных
- Горизонтальное масштабирование

**Схема данных**:
```sql
-- Таблица бронирований
CREATE TABLE bookings (
    booking_id UInt64,
    passenger_id UInt64,
    driver_id UInt64,
    pickup_lat Float64,
    pickup_lon Float64,
    dropoff_lat Float64,
    dropoff_lon Float64,
    price Float64,
    distance Float64,
    duration UInt32,
    status String,
    created_at DateTime,
    completed_at DateTime
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_at)
ORDER BY (created_at, booking_id);

-- Таблица водителей
CREATE TABLE drivers (
    driver_id UInt64,
    rating Float32,
    total_trips UInt32,
    total_earnings Float64,
    online_hours UInt32,
    last_active DateTime,
    city String,
    vehicle_type String
) ENGINE = MergeTree()
ORDER BY driver_id;

-- Таблица платежей
CREATE TABLE payments (
    payment_id UInt64,
    booking_id UInt64,
    amount Float64,
    payment_method String,
    status String,
    processed_at DateTime,
    fraud_score Float32
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(processed_at)
ORDER BY (processed_at, payment_id);
```

### 2. Real-time Analytics (Apache Druid)

**Назначение**: Аналитика в реальном времени для операционных дашбордов

**Функциональность**:
- Sub-second query performance
- Real-time data ingestion
- OLAP запросы
- Time-series аналитика

**Источники данных**:
- Kafka топики в реальном времени
- Batch загрузка из ClickHouse
- Direct API ingestion

**Пример конфигурации**:
```json
{
  "type": "kafka",
  "spec": {
    "ioConfig": {
      "type": "kafka",
      "consumerProperties": {
        "bootstrap.servers": "kafka:9092"
      },
      "topic": "booking-events",
      "inputFormat": {
        "type": "json"
      }
    },
    "tuningConfig": {
      "type": "kafka",
      "maxRowsPerSegment": 5000000
    },
    "dataSchema": {
      "dataSource": "bookings_realtime",
      "timestampSpec": {
        "column": "timestamp",
        "format": "iso"
      },
      "dimensionsSpec": {
        "dimensions": [
          "city",
          "vehicle_type",
          "payment_method"
        ]
      },
      "metricsSpec": [
        {
          "type": "count",
          "name": "count"
        },
        {
          "type": "doubleSum",
          "name": "total_revenue",
          "fieldName": "price"
        }
      ]
    }
  }
}
```

### 3. BI Dashboard (Apache Superset)

**Назначение**: Интерактивные дашборды и визуализация данных

**Функциональность**:
- Drag-and-drop создание дашбордов
- Богатая библиотека визуализаций
- SQL Lab для ad-hoc запросов
- Scheduled reports

**Подключенные источники данных**:
- ClickHouse (основные аналитические данные)
- Apache Druid (real-time данные)
- PostgreSQL (операционные данные)

**Примеры дашбордов**:

#### Executive Dashboard
- Общие KPI компании
- Выручка по дням/месяцам
- Количество поездок
- Средний чек
- Географическое распределение

#### Operations Dashboard
- Активность водителей
- Время отклика
- Загрузка по районам
- Проблемные зоны

#### Financial Dashboard
- Выручка и расходы
- Анализ платежей
- Мошенничество
- Прогнозы доходов

### 4. Operational Analytics (Grafana)

**Назначение**: Мониторинг технических метрик и операционная аналитика

**Источники данных**:
- Prometheus (метрики приложений)
- Loki (логи)
- Jaeger (трейсы)
- ClickHouse (бизнес метрики)

**Дашборды**:
- System Health
- Application Performance
- Business Metrics
- Error Monitoring

## Интеграция с микросервисами

### 1. Data Ingestion из микросервисов

**Kafka Connect Sinks**:
```json
{
  "name": "clickhouse-sink",
  "config": {
    "connector.class": "com.github.housepower.jdbc.sink.ClickHouseSinkConnector",
    "topics": "booking-events,driver-events,payment-events",
    "connection.url": "jdbc:clickhouse://clickhouse:8123/default",
    "auto.create": "true",
    "insert.mode": "upsert"
  }
}
```

**Real-time Stream Processing**:
```python
# Apache Flink job для real-time агрегации
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment

env = StreamExecutionEnvironment.get_execution_environment()
table_env = StreamTableEnvironment.create(env)

# Создание таблицы из Kafka
table_env.execute_sql("""
    CREATE TABLE booking_events (
        booking_id BIGINT,
        passenger_id BIGINT,
        driver_id BIGINT,
        price DOUBLE,
        city STRING,
        event_time TIMESTAMP(3),
        WATERMARK FOR event_time AS event_time - INTERVAL '5' SECOND
    ) WITH (
        'connector' = 'kafka',
        'topic' = 'booking-events',
        'properties.bootstrap.servers' = 'kafka:9092',
        'format' = 'json'
    )
""")

# Агрегация по городам
table_env.execute_sql("""
    CREATE TABLE city_stats AS
    SELECT 
        city,
        COUNT(*) as trip_count,
        AVG(price) as avg_price,
        SUM(price) as total_revenue,
        TUMBLE_START(event_time, INTERVAL '1' MINUTE) as window_start
    FROM booking_events
    GROUP BY city, TUMBLE(event_time, INTERVAL '1' MINUTE)
""")
```

### 2. ETL процессы

**Apache Airflow DAG для ETL**:
```python
from airflow import DAG
from airflow.providers.clickhouse.operators.clickhouse import ClickHouseOperator
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data-team',
    'depends_on_past': False,
    'start_date': datetime(2024, 1, 1),
    'email_on_failure': True,
    'email_on_retry': False,
    'retries': 1,
    'retry_delay': timedelta(minutes=5)
}

dag = DAG(
    'daily_analytics_etl',
    default_args=default_args,
    description='Daily ETL for analytics',
    schedule_interval='0 2 * * *',
    catchup=False
)

# Извлечение данных из микросервисов
extract_bookings = ClickHouseOperator(
    task_id='extract_bookings',
    sql="""
    INSERT INTO analytics.bookings_daily
    SELECT 
        booking_id,
        passenger_id,
        driver_id,
        price,
        distance,
        duration,
        status,
        created_at,
        completed_at
    FROM booking_service.bookings
    WHERE DATE(created_at) = '{{ ds }}'
    """,
    dag=dag
)

# Агрегация метрик
aggregate_metrics = ClickHouseOperator(
    task_id='aggregate_metrics',
    sql="""
    INSERT INTO analytics.daily_metrics
    SELECT 
        DATE(created_at) as date,
        COUNT(*) as total_trips,
        SUM(price) as total_revenue,
        AVG(price) as avg_price,
        AVG(duration) as avg_duration,
        COUNT(DISTINCT passenger_id) as unique_passengers,
        COUNT(DISTINCT driver_id) as active_drivers
    FROM analytics.bookings_daily
    WHERE DATE(created_at) = '{{ ds }}'
    GROUP BY DATE(created_at)
    """,
    dag=dag
)

extract_bookings >> aggregate_metrics
```

## Аналитические запросы

### 1. KPI дашборды

**Ежедневные метрики**:
```sql
-- Основные KPI за день
SELECT 
    DATE(created_at) as date,
    COUNT(*) as total_trips,
    SUM(price) as total_revenue,
    AVG(price) as avg_price,
    AVG(duration) as avg_duration_minutes,
    COUNT(DISTINCT passenger_id) as unique_passengers,
    COUNT(DISTINCT driver_id) as active_drivers,
    SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as completed_trips,
    SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) as cancelled_trips
FROM bookings
WHERE created_at >= today() - INTERVAL 30 DAY
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

**Географическая аналитика**:
```sql
-- Топ районы по выручке
SELECT 
    city,
    COUNT(*) as trip_count,
    SUM(price) as total_revenue,
    AVG(price) as avg_price,
    AVG(duration) as avg_duration
FROM bookings
WHERE created_at >= today() - INTERVAL 7 DAY
GROUP BY city
ORDER BY total_revenue DESC
LIMIT 10;
```

### 2. Операционная аналитика

**Анализ водителей**:
```sql
-- Топ водители по выручке
SELECT 
    d.driver_id,
    d.rating,
    COUNT(b.booking_id) as total_trips,
    SUM(b.price) as total_earnings,
    AVG(b.price) as avg_trip_value,
    AVG(b.duration) as avg_trip_duration
FROM drivers d
JOIN bookings b ON d.driver_id = b.driver_id
WHERE b.created_at >= today() - INTERVAL 30 DAY
GROUP BY d.driver_id, d.rating
ORDER BY total_earnings DESC
LIMIT 20;
```

**Анализ мошенничества**:
```sql
-- Подозрительные транзакции
SELECT 
    p.payment_id,
    p.booking_id,
    p.amount,
    p.fraud_score,
    b.passenger_id,
    b.driver_id,
    p.processed_at
FROM payments p
JOIN bookings b ON p.booking_id = b.booking_id
WHERE p.fraud_score > 0.7
    AND p.processed_at >= today() - INTERVAL 7 DAY
ORDER BY p.fraud_score DESC;
```

## Real-time дашборды

### 1. Operational Dashboard

**Метрики в реальном времени**:
- Количество активных водителей
- Текущий спрос по районам
- Среднее время ожидания
- Выручка за час

**Источник данных**: Apache Druid
**Обновление**: Каждые 30 секунд

### 2. Business Dashboard

**KPI в реальном времени**:
- Поездки за сегодня
- Выручка за сегодня
- Конверсия бронирований
- Средний рейтинг водителей

**Источник данных**: ClickHouse + Druid
**Обновление**: Каждую минуту

## Отчеты и алерты

### 1. Scheduled Reports

**Ежедневные отчеты**:
- Executive Summary
- Operations Report
- Financial Report
- Fraud Analysis

**Еженедельные отчеты**:
- Driver Performance
- Customer Satisfaction
- Market Analysis
- Competitive Intelligence

### 2. Алерты

**Business Alerts**:
- Падение выручки > 20%
- Рост отмен > 15%
- Низкий рейтинг водителей < 4.0
- Высокий уровень мошенничества > 5%

**Technical Alerts**:
- Ошибки в ETL процессах
- Медленные запросы
- Недоступность дашбордов
- Проблемы с подключением к данным

## Безопасность и доступ

### 1. Роли и права доступа

**Executive**: Полный доступ ко всем дашбордам
**Operations Manager**: Операционные дашборды
**Finance Team**: Финансовые отчеты
**Data Analyst**: SQL Lab и создание дашбордов
**Developer**: Технические метрики

### 2. Data Governance

- Маскирование персональных данных
- Аудит доступа к данным
- Retention policies
- Compliance с GDPR

### 3. Performance Optimization

- Материализованные представления
- Индексы для частых запросов
- Партиционирование таблиц
- Кэширование результатов
