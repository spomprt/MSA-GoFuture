# Механизмы обеспечения качества данных

## Обзор

Качество данных является критически важным аспектом для успешной работы ML-моделей и BI-систем. Данный документ описывает комплексный подход к обеспечению качества данных в платформе GoFuture, включающий валидацию, мониторинг, очистку и управление данными на всех этапах их жизненного цикла.

## Принципы обеспечения качества данных

### 1. Data Quality Dimensions

**Completeness (Полнота)**
- Процент заполненных обязательных полей
- Отсутствие пропущенных значений в критических полях
- Полнота временных рядов

**Accuracy (Точность)**
- Соответствие данных реальным значениям
- Корректность форматов данных
- Валидация бизнес-правил

**Consistency (Согласованность)**
- Единообразие данных между системами
- Согласованность ссылочной целостности
- Консистентность форматов

**Validity (Валидность)**
- Соответствие схеме данных
- Корректность типов данных
- Соблюдение ограничений

**Timeliness (Своевременность)**
- Актуальность данных
- Частота обновления
- Задержки в обработке

**Uniqueness (Уникальность)**
- Отсутствие дубликатов
- Уникальность ключевых полей
- Дедупликация записей

## Архитектура системы качества данных

### 1. Data Validation Layer

**Great Expectations**
- Декларативная валидация данных
- Автоматическая генерация тестов
- Интеграция с Apache Airflow
- Отчеты о качестве данных

**Пример конфигурации**:
```python
import great_expectations as ge
from great_expectations.core.batch import RuntimeBatchRequest

# Создание контекста
context = ge.get_context()

# Определение источника данных
datasource_config = {
    "name": "clickhouse_datasource",
    "class_name": "Datasource",
    "execution_engine": {
        "class_name": "SqlAlchemyExecutionEngine",
        "connection_string": "clickhouse://user:password@host:port/database"
    },
    "data_connectors": {
        "default_runtime_data_connector": {
            "class_name": "RuntimeDataConnector",
            "batch_identifiers": ["default_identifier_name"]
        }
    }
}

# Добавление источника данных
context.add_datasource(**datasource_config)

# Создание набора ожиданий
expectation_suite_name = "bookings_quality_suite"
suite = context.create_expectation_suite(
    expectation_suite_name=expectation_suite_name,
    overwrite_existing=True
)

# Определение ожиданий
validator = context.get_validator(
    batch_request=RuntimeBatchRequest(
        datasource_name="clickhouse_datasource",
        data_connector_name="default_runtime_data_connector",
        data_asset_name="bookings",
        batch_identifiers={"default_identifier_name": "default"}
    ),
    expectation_suite_name=expectation_suite_name
)

# Ожидания для таблицы бронирований
validator.expect_column_to_exist("booking_id")
validator.expect_column_values_to_not_be_null("booking_id")
validator.expect_column_values_to_be_unique("booking_id")
validator.expect_column_values_to_be_of_type("booking_id", "int")

validator.expect_column_to_exist("price")
validator.expect_column_values_to_not_be_null("price")
validator.expect_column_values_to_be_between("price", min_value=0, max_value=10000)

validator.expect_column_to_exist("status")
validator.expect_column_values_to_be_in_set("status", ["pending", "confirmed", "completed", "cancelled"])

validator.expect_column_to_exist("created_at")
validator.expect_column_values_to_not_be_null("created_at")
validator.expect_column_values_to_be_between("created_at", 
    min_value="2020-01-01", 
    max_value="2030-12-31"
)

# Сохранение набора ожиданий
validator.save_expectation_suite(discard_failed_expectations=False)
```

### 2. Data Profiling и Monitoring

**Apache Griffin**
- Автоматический профилинг данных
- Мониторинг качества в реальном времени
- Алерты при деградации качества
- Метрики качества данных

**Конфигурация профилирования**:
```json
{
  "name": "bookings_data_profile",
  "data.sources": [
    {
      "name": "bookings_source",
      "connectors": [
        {
          "type": "clickhouse",
          "config": {
            "database": "analytics",
            "table": "bookings",
            "url": "jdbc:clickhouse://clickhouse:8123/analytics"
          }
        }
      ]
    }
  ],
  "data.assets": [
    {
      "name": "bookings_asset",
      "data.source": "bookings_source",
      "rules": [
        {
          "name": "completeness_rule",
          "rule.type": "completeness",
          "rule.parameters": {
            "column": "booking_id",
            "threshold": 0.99
          }
        },
        {
          "name": "accuracy_rule",
          "rule.type": "accuracy",
          "rule.parameters": {
            "column": "price",
            "min": 0,
            "max": 10000,
            "threshold": 0.95
          }
        },
        {
          "name": "uniqueness_rule",
          "rule.type": "uniqueness",
          "rule.parameters": {
            "column": "booking_id",
            "threshold": 1.0
          }
        }
      ]
    }
  ]
}
```

### 3. Data Lineage и Governance

**Apache Atlas**
- Отслеживание происхождения данных
- Управление метаданными
- Data lineage визуализация
- Compliance и аудит

**Пример метаданных**:
```json
{
  "entity": {
    "typeName": "DataSet",
    "attributes": {
      "qualifiedName": "analytics.bookings@go_future",
      "name": "bookings",
      "description": "Таблица бронирований поездок",
      "owner": "data-team",
      "createTime": "2024-01-01T00:00:00Z",
      "updateTime": "2024-01-15T10:30:00Z",
      "schema": {
        "columns": [
          {
            "name": "booking_id",
            "type": "bigint",
            "description": "Уникальный идентификатор бронирования",
            "nullable": false,
            "primaryKey": true
          },
          {
            "name": "passenger_id",
            "type": "bigint",
            "description": "Идентификатор пассажира",
            "nullable": false
          },
          {
            "name": "price",
            "type": "decimal(10,2)",
            "description": "Стоимость поездки",
            "nullable": false
          }
        ]
      }
    }
  }
}
```

## Процессы обеспечения качества данных

### 1. Data Quality Checks в ETL Pipeline

**Pre-processing Checks**:
```python
def validate_input_data(df):
    """Валидация входных данных"""
    
    # Проверка обязательных полей
    required_fields = ['booking_id', 'passenger_id', 'driver_id', 'price']
    for field in required_fields:
        if field not in df.columns:
            raise ValueError(f"Missing required field: {field}")
    
    # Проверка типов данных
    if not df['booking_id'].dtype == 'int64':
        raise ValueError("booking_id must be integer")
    
    if not df['price'].dtype in ['float64', 'int64']:
        raise ValueError("price must be numeric")
    
    # Проверка диапазонов значений
    if df['price'].min() < 0:
        raise ValueError("Price cannot be negative")
    
    if df['price'].max() > 10000:
        raise ValueError("Price seems too high")
    
    # Проверка на дубликаты
    if df['booking_id'].duplicated().any():
        raise ValueError("Duplicate booking_ids found")
    
    return df
```

**Post-processing Checks**:
```python
def validate_processed_data(df):
    """Валидация обработанных данных"""
    
    # Проверка полноты данных
    completeness_score = df.notna().sum().sum() / (df.shape[0] * df.shape[1])
    if completeness_score < 0.95:
        logger.warning(f"Data completeness below threshold: {completeness_score}")
    
    # Проверка статистических аномалий
    price_mean = df['price'].mean()
    price_std = df['price'].std()
    
    # Проверка на выбросы (3 сигмы)
    outliers = df[abs(df['price'] - price_mean) > 3 * price_std]
    if len(outliers) > len(df) * 0.01:  # Более 1% выбросов
        logger.warning(f"High number of price outliers: {len(outliers)}")
    
    return df
```

### 2. Real-time Data Quality Monitoring

**Apache Kafka Streams для мониторинга**:
```java
public class DataQualityMonitor {
    
    @StreamListener("booking-events")
    public void monitorBookingEvents(BookingEvent event) {
        
        // Проверка обязательных полей
        if (event.getBookingId() == null) {
            sendAlert("Missing booking_id", event);
            return;
        }
        
        if (event.getPrice() == null || event.getPrice() <= 0) {
            sendAlert("Invalid price", event);
            return;
        }
        
        // Проверка бизнес-правил
        if (event.getPrice() > 10000) {
            sendAlert("Suspiciously high price", event);
        }
        
        // Проверка временных меток
        if (event.getCreatedAt().isAfter(Instant.now())) {
            sendAlert("Future timestamp", event);
        }
        
        // Обновление метрик качества
        updateQualityMetrics(event);
    }
    
    private void sendAlert(String message, BookingEvent event) {
        Alert alert = new Alert(
            "DATA_QUALITY",
            message,
            event.getBookingId(),
            Instant.now()
        );
        
        alertService.sendAlert(alert);
    }
}
```

### 3. Data Cleansing и Enrichment

**Автоматическая очистка данных**:
```python
def clean_booking_data(df):
    """Очистка данных бронирований"""
    
    # Удаление дубликатов
    df = df.drop_duplicates(subset=['booking_id'])
    
    # Заполнение пропущенных значений
    df['city'] = df['city'].fillna('Unknown')
    df['vehicle_type'] = df['vehicle_type'].fillna('standard')
    
    # Исправление очевидных ошибок
    df['price'] = df['price'].clip(lower=0, upper=10000)
    
    # Нормализация текстовых полей
    df['status'] = df['status'].str.lower().str.strip()
    
    # Валидация геолокации
    df = df[
        (df['pickup_lat'].between(-90, 90)) &
        (df['pickup_lon'].between(-180, 180)) &
        (df['dropoff_lat'].between(-90, 90)) &
        (df['dropoff_lon'].between(-180, 180))
    ]
    
    return df
```

**Обогащение данных**:
```python
def enrich_booking_data(df):
    """Обогащение данных бронирований"""
    
    # Добавление временных признаков
    df['hour'] = df['created_at'].dt.hour
    df['day_of_week'] = df['created_at'].dt.dayofweek
    df['is_weekend'] = df['day_of_week'].isin([5, 6])
    
    # Добавление географических признаков
    df['distance_km'] = calculate_distance(
        df['pickup_lat'], df['pickup_lon'],
        df['dropoff_lat'], df['dropoff_lon']
    )
    
    # Добавление категории цены
    df['price_category'] = pd.cut(
        df['price'],
        bins=[0, 100, 300, 500, 1000, float('inf')],
        labels=['low', 'medium', 'high', 'premium', 'luxury']
    )
    
    return df
```

## Мониторинг качества данных

### 1. Data Quality Dashboard

**Метрики качества**:
- Completeness Score
- Accuracy Score
- Consistency Score
- Validity Score
- Timeliness Score
- Uniqueness Score

**Визуализация трендов**:
- Графики качества данных по времени
- Топ проблемных полей
- Географическое распределение проблем
- Корреляция между метриками

### 2. Алерты и уведомления

**Уровни алертов**:
- **Critical**: Полная остановка пайплайна
- **Warning**: Деградация качества > 10%
- **Info**: Изменения в схеме данных

**Каналы уведомлений**:
- Slack/Teams для команды данных
- Email для критических проблем
- SMS для экстренных ситуаций

### 3. Автоматическое исправление

**Правила автоисправления**:
```python
def auto_fix_data_quality(df):
    """Автоматическое исправление проблем качества"""
    
    fixes_applied = []
    
    # Исправление очевидных ошибок
    if df['price'].min() < 0:
        df.loc[df['price'] < 0, 'price'] = 0
        fixes_applied.append("Fixed negative prices")
    
    # Заполнение пропущенных значений по умолчанию
    if df['city'].isna().any():
        df['city'] = df['city'].fillna('Unknown')
        fixes_applied.append("Filled missing cities")
    
    # Удаление явных дубликатов
    initial_count = len(df)
    df = df.drop_duplicates(subset=['booking_id'])
    if len(df) < initial_count:
        fixes_applied.append(f"Removed {initial_count - len(df)} duplicates")
    
    return df, fixes_applied
```

## Compliance и аудит

### 1. GDPR Compliance

**Персональные данные**:
- Анонимизация PII
- Право на забвение
- Согласие на обработку
- Минимизация данных

**Реализация**:
```python
def anonymize_personal_data(df):
    """Анонимизация персональных данных"""
    
    # Хеширование идентификаторов
    df['passenger_id'] = df['passenger_id'].apply(lambda x: hashlib.sha256(str(x).encode()).hexdigest()[:16])
    df['driver_id'] = df['driver_id'].apply(lambda x: hashlib.sha256(str(x).encode()).hexdigest()[:16])
    
    # Удаление точных координат
    df['pickup_area'] = df['pickup_lat'].round(2)  # Округление до ~1км
    df['dropoff_area'] = df['dropoff_lat'].round(2)
    
    # Удаление исходных координат
    df = df.drop(['pickup_lat', 'pickup_lon', 'dropoff_lat', 'dropoff_lon'], axis=1)
    
    return df
```

### 2. Data Retention Policies

**Политики хранения**:
- Сырые данные: 90 дней
- Обработанные данные: 2 года
- Агрегированные данные: 5 лет
- Метаданные: бессрочно

**Автоматическое удаление**:
```python
def apply_retention_policy():
    """Применение политик хранения данных"""
    
    # Удаление старых сырых данных
    cutoff_date = datetime.now() - timedelta(days=90)
    
    clickhouse_client.execute(f"""
        DELETE FROM raw_data.bookings 
        WHERE created_at < '{cutoff_date.strftime('%Y-%m-%d')}'
    """)
    
    # Архивирование обработанных данных
    archive_date = datetime.now() - timedelta(days=730)
    
    clickhouse_client.execute(f"""
        INSERT INTO archive.bookings 
        SELECT * FROM analytics.bookings 
        WHERE created_at < '{archive_date.strftime('%Y-%m-%d')}'
    """)
    
    clickhouse_client.execute(f"""
        DELETE FROM analytics.bookings 
        WHERE created_at < '{archive_date.strftime('%Y-%m-%d')}'
    """)
```

## Метрики и KPI качества данных

### 1. Технические метрики

- **Data Quality Score**: Общий балл качества (0-100)
- **Error Rate**: Процент записей с ошибками
- **Completeness Rate**: Процент заполненных полей
- **Accuracy Rate**: Процент корректных значений
- **Timeliness**: Задержка в обработке данных

### 2. Бизнес-метрики

- **Data Trust Score**: Уровень доверия к данным
- **ML Model Performance**: Влияние качества на модели
- **Business Impact**: Влияние на бизнес-решения
- **Compliance Score**: Соответствие требованиям

### 3. Операционные метрики

- **Processing Time**: Время обработки данных
- **Storage Efficiency**: Эффективность хранения
- **Query Performance**: Производительность запросов
- **Alert Frequency**: Частота алертов качества

## Лучшие практики

### 1. Проактивный подход

- Профилирование данных на раннем этапе
- Предотвращение проблем до их возникновения
- Автоматизация проверок качества
- Непрерывный мониторинг

### 2. Культура качества данных

- Обучение команды принципам качества
- Ответственность за качество данных
- Регулярные ретроспективы качества
- Интеграция качества в процессы разработки

### 3. Техническая реализация

- Использование современных инструментов
- Автоматизация рутинных задач
- Масштабируемая архитектура
- Интеграция с существующими системами
