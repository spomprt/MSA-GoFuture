# План миграции данных GoFuture

## Обзор

Данный документ описывает комплексный план миграции данных от монолитной архитектуры к микросервисной с учетом большого объема данных (более 100 миллионов записей) и требований к непрерывности бизнеса.

## Стратегия миграции

### 1. Общие принципы

#### Zero-Downtime Migration
- Миграция без остановки сервиса
- Параллельная работа монолита и микросервисов
- Постепенное переключение трафика

#### Data Consistency
- Eventual consistency для большинства операций
- Strong consistency для критических операций
- Saga pattern для распределенных транзакций

#### Rollback Capability
- Возможность отката на любом этапе
- Сохранение точек восстановления
- Автоматические проверки целостности данных

## Этапы миграции по сервисам

### Этап 1: Identity Service (Месяцы 1-2)

#### Объем данных
- **Пользователи**: ~50M записей
- **Роли и разрешения**: ~1M записей
- **Сессии**: ~10M активных записей
- **Общий размер**: ~500GB

#### План миграции

##### Фаза 1: Подготовка (Неделя 1)
```sql
-- Создание новой БД для Identity Service
CREATE DATABASE identity_service_db;

-- Создание таблиц
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE,
    password_hash VARCHAR(255),
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE roles (
    id UUID PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE user_roles (
    user_id UUID REFERENCES users(id),
    role_id UUID REFERENCES roles(id),
    assigned_at TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE sessions (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);
```

##### Фаза 2: Начальная миграция (Неделя 2)
```python
# Скрипт миграции пользователей
class UserMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.identity_db = IdentityDB()
        self.batch_size = 10000
        self.migration_logger = MigrationLogger()
    
    def migrate_users(self):
        """Миграция пользователей"""
        total_users = self.monolith_db.count('users')
        migrated_count = 0
        
        for offset in range(0, total_users, self.batch_size):
            users = self.monolith_db.get_users_batch(offset, self.batch_size)
            
            for user in users:
                try:
                    # Трансформация данных
                    transformed_user = self.transform_user(user)
                    
                    # Вставка в новую БД
                    self.identity_db.insert_user(transformed_user)
                    
                    migrated_count += 1
                    
                    # Логирование прогресса
                    if migrated_count % 1000 == 0:
                        self.migration_logger.log_progress(
                            'users', migrated_count, total_users
                        )
                        
                except Exception as e:
                    self.migration_logger.log_error('users', user.id, str(e))
            
            # Пауза между батчами
            time.sleep(0.1)
    
    def transform_user(self, user):
        """Трансформация данных пользователя"""
        return {
            'id': user.id,
            'email': user.email,
            'phone': user.phone,
            'password_hash': user.password_hash,
            'status': user.status,
            'created_at': user.created_at,
            'updated_at': user.updated_at
        }
```

##### Фаза 3: Синхронизация (Недели 3-4)
```python
# Синхронизация данных в реальном времени
class DataSyncService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.identity_db = IdentityDB()
        self.kafka_producer = KafkaProducer()
        self.sync_queue = SyncQueue()
    
    def start_sync(self):
        """Запуск синхронизации"""
        # Подписка на изменения в монолите
        self.monolith_db.subscribe_to_changes('users', self.handle_user_change)
        self.monolith_db.subscribe_to_changes('roles', self.handle_role_change)
        self.monolith_db.subscribe_to_changes('sessions', self.handle_session_change)
    
    def handle_user_change(self, change_event):
        """Обработка изменения пользователя"""
        if change_event.operation == 'INSERT':
            self.identity_db.insert_user(change_event.data)
        elif change_event.operation == 'UPDATE':
            self.identity_db.update_user(change_event.data)
        elif change_event.operation == 'DELETE':
            self.identity_db.delete_user(change_event.data['id'])
        
        # Отправка события в Kafka
        self.kafka_producer.send('user_changed', change_event)
```

#### Валидация данных
```python
# Валидация мигрированных данных
class DataValidator:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.identity_db = IdentityDB()
    
    def validate_migration(self):
        """Валидация миграции"""
        validation_results = {}
        
        # Проверка количества записей
        monolith_count = self.monolith_db.count('users')
        identity_count = self.identity_db.count('users')
        validation_results['user_count'] = {
            'monolith': monolith_count,
            'identity': identity_count,
            'match': monolith_count == identity_count
        }
        
        # Проверка целостности данных
        validation_results['data_integrity'] = self.check_data_integrity()
        
        # Проверка производительности
        validation_results['performance'] = self.check_performance()
        
        return validation_results
    
    def check_data_integrity(self):
        """Проверка целостности данных"""
        # Проверка уникальности email
        duplicate_emails = self.identity_db.find_duplicate_emails()
        
        # Проверка ссылочной целостности
        orphaned_roles = self.identity_db.find_orphaned_roles()
        
        return {
            'duplicate_emails': len(duplicate_emails),
            'orphaned_roles': len(orphaned_roles),
            'integrity_score': self.calculate_integrity_score()
        }
```

---

### Этап 2: Payment Service (Месяцы 3-4)

#### Объем данных
- **Платежи**: ~200M записей
- **Способы оплаты**: ~50M записей
- **Возвраты**: ~5M записей
- **Общий размер**: ~2TB

#### План миграции

##### Фаза 1: Подготовка (Неделя 1)
```sql
-- Создание БД для Payment Service
CREATE DATABASE payment_service_db;

-- Создание таблиц
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    booking_id UUID NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'RUB',
    status VARCHAR(20) NOT NULL,
    payment_method_id UUID NOT NULL,
    external_transaction_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE payment_methods (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    type VARCHAR(20) NOT NULL, -- card, wallet, bank_account
    provider VARCHAR(50) NOT NULL, -- yandex_pay, sberbank, etc
    masked_number VARCHAR(20),
    expiry_date DATE,
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE refunds (
    id UUID PRIMARY KEY,
    payment_id UUID REFERENCES payments(id),
    amount DECIMAL(10,2) NOT NULL,
    reason VARCHAR(100),
    status VARCHAR(20) NOT NULL,
    processed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);
```

##### Фаза 2: Миграция платежей (Недели 2-3)
```python
# Миграция платежей
class PaymentMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.payment_db = PaymentDB()
        self.batch_size = 5000  # Меньший размер из-за сложности данных
        self.encryption_service = EncryptionService()
    
    def migrate_payments(self):
        """Миграция платежей"""
        total_payments = self.monolith_db.count('payments')
        migrated_count = 0
        
        for offset in range(0, total_payments, self.batch_size):
            payments = self.monolith_db.get_payments_batch(offset, self.batch_size)
            
            for payment in payments:
                try:
                    # Шифрование чувствительных данных
                    encrypted_payment = self.encrypt_payment_data(payment)
                    
                    # Трансформация данных
                    transformed_payment = self.transform_payment(encrypted_payment)
                    
                    # Вставка в новую БД
                    self.payment_db.insert_payment(transformed_payment)
                    
                    migrated_count += 1
                    
                    # Логирование прогресса
                    if migrated_count % 1000 == 0:
                        self.log_progress('payments', migrated_count, total_payments)
                        
                except Exception as e:
                    self.log_error('payments', payment.id, str(e))
            
            # Пауза между батчами
            time.sleep(0.2)
    
    def encrypt_payment_data(self, payment):
        """Шифрование чувствительных данных"""
        if payment.card_number:
            payment.card_number = self.encryption_service.encrypt(payment.card_number)
        if payment.cvv:
            payment.cvv = self.encryption_service.encrypt(payment.cvv)
        return payment
```

##### Фаза 3: Миграция способов оплаты (Неделя 4)
```python
# Миграция способов оплаты
class PaymentMethodMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.payment_db = PaymentDB()
        self.batch_size = 10000
    
    def migrate_payment_methods(self):
        """Миграция способов оплаты"""
        total_methods = self.monolith_db.count('payment_methods')
        migrated_count = 0
        
        for offset in range(0, total_methods, self.batch_size):
            methods = self.monolith_db.get_payment_methods_batch(offset, self.batch_size)
            
            for method in methods:
                try:
                    # Трансформация данных
                    transformed_method = self.transform_payment_method(method)
                    
                    # Вставка в новую БД
                    self.payment_db.insert_payment_method(transformed_method)
                    
                    migrated_count += 1
                    
                except Exception as e:
                    self.log_error('payment_methods', method.id, str(e))
            
            time.sleep(0.1)
    
    def transform_payment_method(self, method):
        """Трансформация способа оплаты"""
        return {
            'id': method.id,
            'user_id': method.user_id,
            'type': method.type,
            'provider': method.provider,
            'masked_number': method.masked_number,
            'expiry_date': method.expiry_date,
            'is_default': method.is_default,
            'created_at': method.created_at,
            'updated_at': method.updated_at
        }
```

#### Валидация платежей
```python
# Валидация миграции платежей
class PaymentValidator:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.payment_db = PaymentDB()
    
    def validate_payment_migration(self):
        """Валидация миграции платежей"""
        validation_results = {}
        
        # Проверка суммы платежей
        monolith_total = self.monolith_db.sum_payments()
        payment_total = self.payment_db.sum_payments()
        
        validation_results['payment_totals'] = {
            'monolith': monolith_total,
            'payment_service': payment_total,
            'difference': abs(monolith_total - payment_total),
            'match': abs(monolith_total - payment_total) < 0.01
        }
        
        # Проверка статусов платежей
        validation_results['payment_statuses'] = self.check_payment_statuses()
        
        # Проверка ссылочной целостности
        validation_results['referential_integrity'] = self.check_referential_integrity()
        
        return validation_results
```

---

### Этап 3: Driver Service (Месяцы 5-6)

#### Объем данных
- **Водители**: ~2M записей
- **Документы**: ~10M записей
- **Статусы**: ~50M записей
- **Общий размер**: ~1TB

#### План миграции

##### Фаза 1: Подготовка (Неделя 1)
```sql
-- Создание БД для Driver Service
CREATE DATABASE driver_service_db;

-- Создание таблиц
CREATE TABLE drivers (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    license_number VARCHAR(50) UNIQUE NOT NULL,
    license_expiry DATE NOT NULL,
    status VARCHAR(20) NOT NULL, -- active, inactive, suspended
    rating DECIMAL(3,2) DEFAULT 0.00,
    total_trips INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE driver_documents (
    id UUID PRIMARY KEY,
    driver_id UUID REFERENCES drivers(id),
    document_type VARCHAR(50) NOT NULL, -- license, passport, insurance
    document_number VARCHAR(100) NOT NULL,
    expiry_date DATE,
    status VARCHAR(20) NOT NULL, -- valid, expired, pending
    uploaded_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE driver_status_history (
    id UUID PRIMARY KEY,
    driver_id UUID REFERENCES drivers(id),
    status VARCHAR(20) NOT NULL,
    reason TEXT,
    changed_at TIMESTAMP DEFAULT NOW(),
    changed_by UUID
);
```

##### Фаза 2: Миграция водителей (Недели 2-3)
```python
# Миграция водителей
class DriverMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.driver_db = DriverDB()
        self.batch_size = 10000
        self.geo_service = GeographyService()
    
    def migrate_drivers(self):
        """Миграция водителей"""
        total_drivers = self.monolith_db.count('drivers')
        migrated_count = 0
        
        for offset in range(0, total_drivers, self.batch_size):
            drivers = self.monolith_db.get_drivers_batch(offset, self.batch_size)
            
            for driver in drivers:
                try:
                    # Валидация данных водителя
                    if not self.validate_driver_data(driver):
                        self.log_error('drivers', driver.id, 'Invalid driver data')
                        continue
                    
                    # Трансформация данных
                    transformed_driver = self.transform_driver(driver)
                    
                    # Вставка в новую БД
                    self.driver_db.insert_driver(transformed_driver)
                    
                    # Миграция документов водителя
                    self.migrate_driver_documents(driver.id)
                    
                    migrated_count += 1
                    
                except Exception as e:
                    self.log_error('drivers', driver.id, str(e))
            
            time.sleep(0.1)
    
    def validate_driver_data(self, driver):
        """Валидация данных водителя"""
        if not driver.license_number:
            return False
        if not driver.license_expiry:
            return False
        if driver.license_expiry < datetime.now():
            return False
        return True
    
    def migrate_driver_documents(self, driver_id):
        """Миграция документов водителя"""
        documents = self.monolith_db.get_driver_documents(driver_id)
        
        for document in documents:
            try:
                transformed_document = self.transform_document(document)
                self.driver_db.insert_document(transformed_document)
            except Exception as e:
                self.log_error('documents', document.id, str(e))
```

##### Фаза 3: Миграция геолокационных данных (Неделя 4)
```python
# Миграция геолокационных данных
class GeoDataMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.elasticsearch = ElasticsearchClient()
        self.batch_size = 5000
    
    def migrate_driver_locations(self):
        """Миграция местоположений водителей"""
        total_locations = self.monolith_db.count('driver_locations')
        migrated_count = 0
        
        for offset in range(0, total_locations, self.batch_size):
            locations = self.monolith_db.get_driver_locations_batch(offset, self.batch_size)
            
            for location in locations:
                try:
                    # Трансформация геоданных
                    transformed_location = self.transform_location(location)
                    
                    # Индексация в Elasticsearch
                    self.elasticsearch.index_driver_location(transformed_location)
                    
                    migrated_count += 1
                    
                except Exception as e:
                    self.log_error('locations', location.id, str(e))
            
            time.sleep(0.1)
    
    def transform_location(self, location):
        """Трансформация геолокационных данных"""
        return {
            'driver_id': location.driver_id,
            'latitude': float(location.latitude),
            'longitude': float(location.longitude),
            'accuracy': location.accuracy,
            'timestamp': location.timestamp,
            'status': location.status
        }
```

---

### Этап 4: Booking Service (Месяцы 7-8)

#### Объем данных
- **Бронирования**: ~500M записей
- **Статусы поездок**: ~1B записей
- **История изменений**: ~2B записей
- **Общий размер**: ~5TB

#### План миграции

##### Фаза 1: Подготовка (Неделя 1)
```sql
-- Создание БД для Booking Service
CREATE DATABASE booking_service_db;

-- Создание таблиц
CREATE TABLE bookings (
    id UUID PRIMARY KEY,
    passenger_id UUID NOT NULL,
    driver_id UUID,
    pickup_address TEXT NOT NULL,
    dropoff_address TEXT NOT NULL,
    pickup_latitude DECIMAL(10,8),
    pickup_longitude DECIMAL(11,8),
    dropoff_latitude DECIMAL(10,8),
    dropoff_longitude DECIMAL(11,8),
    estimated_fare DECIMAL(10,2),
    actual_fare DECIMAL(10,2),
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE trip_status_history (
    id UUID PRIMARY KEY,
    booking_id UUID REFERENCES bookings(id),
    status VARCHAR(20) NOT NULL,
    timestamp TIMESTAMP DEFAULT NOW(),
    driver_id UUID,
    location_latitude DECIMAL(10,8),
    location_longitude DECIMAL(11,8)
);

CREATE TABLE booking_events (
    id UUID PRIMARY KEY,
    booking_id UUID REFERENCES bookings(id),
    event_type VARCHAR(50) NOT NULL,
    event_data JSONB,
    timestamp TIMESTAMP DEFAULT NOW()
);
```

##### Фаза 2: Миграция бронирований (Недели 2-4)
```python
# Миграция бронирований
class BookingMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.booking_db = BookingDB()
        self.batch_size = 2000  # Меньший размер из-за сложности
        self.event_store = EventStore()
    
    def migrate_bookings(self):
        """Миграция бронирований"""
        total_bookings = self.monolith_db.count('bookings')
        migrated_count = 0
        
        for offset in range(0, total_bookings, self.batch_size):
            bookings = self.monolith_db.get_bookings_batch(offset, self.batch_size)
            
            for booking in bookings:
                try:
                    # Трансформация данных бронирования
                    transformed_booking = self.transform_booking(booking)
                    
                    # Вставка в новую БД
                    self.booking_db.insert_booking(transformed_booking)
                    
                    # Миграция истории статусов
                    self.migrate_booking_status_history(booking.id)
                    
                    # Миграция событий
                    self.migrate_booking_events(booking.id)
                    
                    migrated_count += 1
                    
                except Exception as e:
                    self.log_error('bookings', booking.id, str(e))
            
            time.sleep(0.2)
    
    def migrate_booking_status_history(self, booking_id):
        """Миграция истории статусов бронирования"""
        status_history = self.monolith_db.get_booking_status_history(booking_id)
        
        for status in status_history:
            try:
                transformed_status = self.transform_status(status)
                self.booking_db.insert_status_history(transformed_status)
            except Exception as e:
                self.log_error('status_history', status.id, str(e))
    
    def migrate_booking_events(self, booking_id):
        """Миграция событий бронирования"""
        events = self.monolith_db.get_booking_events(booking_id)
        
        for event in events:
            try:
                transformed_event = self.transform_event(event)
                self.event_store.store_event(transformed_event)
            except Exception as e:
                self.log_error('events', event.id, str(e))
```

---

### Этап 5: Analytics Service (Месяцы 9-10)

#### Объем данных
- **События**: ~10B записей
- **Метрики**: ~1B записей
- **Отчеты**: ~100M записей
- **Общий размер**: ~20TB

#### План миграции

##### Фаза 1: Подготовка ClickHouse (Неделя 1)
```sql
-- Создание БД для Analytics Service
CREATE DATABASE analytics_service_db;

-- Создание таблиц в ClickHouse
CREATE TABLE events (
    event_id UUID,
    event_type String,
    user_id UUID,
    driver_id UUID,
    booking_id UUID,
    timestamp DateTime64(3),
    properties Map(String, String),
    created_at DateTime64(3) DEFAULT now()
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (event_type, timestamp);

CREATE TABLE metrics (
    metric_id UUID,
    metric_name String,
    metric_value Float64,
    dimensions Map(String, String),
    timestamp DateTime64(3),
    created_at DateTime64(3) DEFAULT now()
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (metric_name, timestamp);

CREATE TABLE reports (
    report_id UUID,
    report_name String,
    report_data String,
    generated_at DateTime64(3),
    created_at DateTime64(3) DEFAULT now()
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(generated_at)
ORDER BY (report_name, generated_at);
```

##### Фаза 2: Миграция событий (Недели 2-4)
```python
# Миграция аналитических данных
class AnalyticsMigrationService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.clickhouse = ClickHouseClient()
        self.batch_size = 50000  # Больший размер для ClickHouse
        self.compression_service = CompressionService()
    
    def migrate_events(self):
        """Миграция событий"""
        total_events = self.monolith_db.count('events')
        migrated_count = 0
        
        for offset in range(0, total_events, self.batch_size):
            events = self.monolith_db.get_events_batch(offset, self.batch_size)
            
            # Трансформация батча событий
            transformed_events = []
            for event in events:
                try:
                    transformed_event = self.transform_event(event)
                    transformed_events.append(transformed_event)
                except Exception as e:
                    self.log_error('events', event.id, str(e))
            
            # Массовая вставка в ClickHouse
            if transformed_events:
                self.clickhouse.bulk_insert('events', transformed_events)
                migrated_count += len(transformed_events)
            
            # Логирование прогресса
            if migrated_count % 100000 == 0:
                self.log_progress('events', migrated_count, total_events)
            
            time.sleep(0.1)
    
    def transform_event(self, event):
        """Трансформация события"""
        return {
            'event_id': event.id,
            'event_type': event.type,
            'user_id': event.user_id,
            'driver_id': event.driver_id,
            'booking_id': event.booking_id,
            'timestamp': event.timestamp,
            'properties': event.properties,
            'created_at': event.created_at
        }
```

---

## Общие механизмы миграции

### 1. Data Validation Framework

```python
# Фреймворк валидации данных
class DataValidationFramework:
    def __init__(self):
        self.validators = {}
        self.report_generator = ReportGenerator()
    
    def register_validator(self, service_name, validator):
        """Регистрация валидатора для сервиса"""
        self.validators[service_name] = validator
    
    def validate_service_migration(self, service_name):
        """Валидация миграции сервиса"""
        validator = self.validators.get(service_name)
        if not validator:
            raise ValueError(f"No validator found for {service_name}")
        
        validation_results = validator.validate()
        
        # Генерация отчета
        report = self.report_generator.generate_report(
            service_name, validation_results
        )
        
        return report
    
    def validate_all_services(self):
        """Валидация всех сервисов"""
        all_results = {}
        
        for service_name, validator in self.validators.items():
            try:
                results = self.validate_service_migration(service_name)
                all_results[service_name] = results
            except Exception as e:
                all_results[service_name] = {'error': str(e)}
        
        return all_results
```

### 2. Performance Monitoring

```python
# Мониторинг производительности миграции
class MigrationPerformanceMonitor:
    def __init__(self):
        self.metrics_collector = MetricsCollector()
        self.performance_thresholds = {
            'migration_rate': 1000,  # записей в секунду
            'error_rate': 0.01,      # 1% ошибок
            'memory_usage': 0.8,     # 80% памяти
            'cpu_usage': 0.8         # 80% CPU
        }
    
    def monitor_migration(self, service_name, migration_func):
        """Мониторинг миграции"""
        start_time = time.time()
        start_memory = psutil.virtual_memory().used
        start_cpu = psutil.cpu_percent()
        
        try:
            # Запуск миграции
            result = migration_func()
            
            # Сбор метрик
            end_time = time.time()
            end_memory = psutil.virtual_memory().used
            end_cpu = psutil.cpu_percent()
            
            metrics = {
                'duration': end_time - start_time,
                'memory_used': end_memory - start_memory,
                'cpu_usage': end_cpu,
                'success': True
            }
            
            # Проверка пороговых значений
            self.check_performance_thresholds(service_name, metrics)
            
            return result, metrics
            
        except Exception as e:
            metrics = {
                'error': str(e),
                'success': False
            }
            return None, metrics
    
    def check_performance_thresholds(self, service_name, metrics):
        """Проверка пороговых значений"""
        for threshold_name, threshold_value in self.performance_thresholds.items():
            if threshold_name in metrics:
                if metrics[threshold_name] > threshold_value:
                    self.alert_manager.send_alert(
                        f"Performance threshold exceeded for {service_name}: "
                        f"{threshold_name} = {metrics[threshold_name]}"
                    )
```

### 3. Rollback Mechanisms

```python
# Механизмы отката
class RollbackManager:
    def __init__(self):
        self.backup_service = BackupService()
        self.rollback_logger = RollbackLogger()
        self.rollback_points = {}
    
    def create_rollback_point(self, service_name, description):
        """Создание точки отката"""
        rollback_point = {
            'service_name': service_name,
            'description': description,
            'timestamp': datetime.now(),
            'backup_id': self.backup_service.create_backup(service_name),
            'config_snapshot': self.get_config_snapshot(service_name),
            'data_snapshot': self.get_data_snapshot(service_name)
        }
        
        rollback_id = f"{service_name}_{int(time.time())}"
        self.rollback_points[rollback_id] = rollback_point
        
        return rollback_id
    
    def execute_rollback(self, rollback_id):
        """Выполнение отката"""
        rollback_point = self.rollback_points.get(rollback_id)
        if not rollback_point:
            raise ValueError(f"Rollback point {rollback_id} not found")
        
        service_name = rollback_point['service_name']
        
        try:
            # Восстановление из бэкапа
            self.backup_service.restore_backup(
                service_name, 
                rollback_point['backup_id']
            )
            
            # Восстановление конфигурации
            self.restore_config_snapshot(
                service_name, 
                rollback_point['config_snapshot']
            )
            
            # Восстановление данных
            self.restore_data_snapshot(
                service_name, 
                rollback_point['data_snapshot']
            )
            
            # Логирование успешного отката
            self.rollback_logger.log_rollback_success(rollback_id)
            
        except Exception as e:
            # Логирование ошибки отката
            self.rollback_logger.log_rollback_error(rollback_id, str(e))
            raise
```

## Заключение

Представленный план миграции данных обеспечивает:

1. **Безопасную миграцию** - с возможностью отката на любом этапе
2. **Минимальное время простоя** - через параллельную работу систем
3. **Целостность данных** - через валидацию и проверки
4. **Масштабируемость** - через батчевую обработку
5. **Мониторинг** - через comprehensive observability

Ключевые принципы:
- **Data safety first** - безопасность данных превыше всего
- **Gradual approach** - постепенный подход к миграции
- **Validation driven** - решения на основе валидации
- **Performance aware** - учет производительности
- **Rollback ready** - всегда есть план отката

Общее время миграции: **10 месяцев**  
Общий объем данных: **~30TB**  
Количество записей: **~15B**  
Ожидаемое время простоя: **< 1 час**
