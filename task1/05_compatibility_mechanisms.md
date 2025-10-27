# Механизмы обеспечения обратной совместимости GoFuture

## Обзор

Данный документ описывает комплексные механизмы обеспечения обратной совместимости во время перехода от монолитной архитектуры к микросервисной. Эти механизмы обеспечивают непрерывность бизнес-процессов и минимизируют риски во время миграции.

## 1. API Gateway - Универсальный адаптер

### 1.1 Назначение
API Gateway служит единой точкой входа для всех клиентов и обеспечивает прозрачную маршрутизацию между микросервисами и монолитом.

### 1.2 Ключевые функции

#### Маршрутизация запросов
```yaml
# Kong API Gateway конфигурация
services:
  - name: booking-service
    url: http://booking-service:8080
    fallback: http://monolith:8000
    routes:
      - name: booking-api
        paths: ["/api/v1/bookings"]
        methods: ["GET", "POST", "PUT", "DELETE"]
        plugins:
          - name: request-transformer
            config:
              add:
                headers: ["X-Service: booking", "X-Version: v1"]
              remove:
                headers: ["X-Legacy"]
```

#### Версионирование API
```python
# API versioning middleware
class APIVersionMiddleware:
    def __init__(self):
        self.version_routes = {
            'v1': 'monolith',
            'v2': 'microservices'
        }
    
    def route_request(self, request):
        version = request.headers.get('API-Version', 'v1')
        service = self.version_routes.get(version, 'monolith')
        return self.route_to_service(service, request)
```

#### Fallback механизм
```python
# Fallback service implementation
class FallbackService:
    def __init__(self):
        self.circuit_breaker = CircuitBreaker()
        self.health_checker = HealthChecker()
    
    def handle_request(self, request):
        try:
            # Попытка обращения к микросервису
            if self.health_checker.is_healthy('microservice'):
                return self.call_microservice(request)
        except Exception as e:
            # Fallback на монолит
            return self.call_monolith(request)
```

### 1.3 Преимущества
- **Прозрачность**: Клиенты не знают о внутренней архитектуре
- **Гибкость**: Легкое переключение между сервисами
- **Мониторинг**: Централизованное логирование и метрики
- **Безопасность**: Единая точка для аутентификации и авторизации

## 2. Data Synchronization Layer

### 2.1 Назначение
Обеспечивает синхронизацию данных между монолитом и микросервисами во время переходного периода.

### 2.2 Архитектура синхронизации

#### Двунаправленная репликация
```python
# Data synchronization service
class DataSyncService:
    def __init__(self):
        self.monolith_db = MonolithDB()
        self.microservice_db = MicroserviceDB()
        self.conflict_resolver = ConflictResolver()
    
    def sync_to_microservice(self, table_name, data):
        """Синхронизация данных из монолита в микросервис"""
        try:
            # Проверка на конфликты
            conflicts = self.check_conflicts(table_name, data)
            if conflicts:
                resolved_data = self.conflict_resolver.resolve(conflicts)
            else:
                resolved_data = data
            
            # Запись в микросервис
            self.microservice_db.write(table_name, resolved_data)
            
            # Логирование синхронизации
            self.log_sync_event('monolith_to_microservice', table_name, data)
            
        except Exception as e:
            self.handle_sync_error(e, table_name, data)
    
    def sync_from_microservice(self, service_name, data):
        """Синхронизация данных из микросервиса в монолит"""
        try:
            # Валидация данных
            validated_data = self.validate_data(service_name, data)
            
            # Запись в монолит
            self.monolith_db.write(service_name, validated_data)
            
            # Логирование синхронизации
            self.log_sync_event('microservice_to_monolith', service_name, data)
            
        except Exception as e:
            self.handle_sync_error(e, service_name, data)
```

#### Конфликт-резолюшн
```python
# Conflict resolution strategies
class ConflictResolver:
    def __init__(self):
        self.strategies = {
            'timestamp': self.resolve_by_timestamp,
            'version': self.resolve_by_version,
            'business_rules': self.resolve_by_business_rules
        }
    
    def resolve(self, conflicts):
        """Разрешение конфликтов данных"""
        for conflict in conflicts:
            strategy = self.get_strategy(conflict.table_name)
            resolved_data = self.strategies[strategy](conflict)
            yield resolved_data
    
    def resolve_by_timestamp(self, conflict):
        """Разрешение по времени последнего обновления"""
        if conflict.monolith_timestamp > conflict.microservice_timestamp:
            return conflict.monolith_data
        else:
            return conflict.microservice_data
    
    def resolve_by_version(self, conflict):
        """Разрешение по версии данных"""
        if conflict.monolith_version > conflict.microservice_version:
            return conflict.monolith_data
        else:
            return conflict.microservice_data
```

### 2.3 Синхронизация в реальном времени
```python
# Real-time synchronization
class RealTimeSync:
    def __init__(self):
        self.kafka_producer = KafkaProducer()
        self.kafka_consumer = KafkaConsumer()
        self.sync_queue = SyncQueue()
    
    def start_sync(self):
        """Запуск синхронизации в реальном времени"""
        # Подписка на события монолита
        self.kafka_consumer.subscribe('monolith_events')
        
        # Подписка на события микросервисов
        self.kafka_consumer.subscribe('microservice_events')
        
        # Обработка событий
        for event in self.kafka_consumer:
            self.process_sync_event(event)
    
    def process_sync_event(self, event):
        """Обработка события синхронизации"""
        if event.source == 'monolith':
            self.sync_to_microservice(event)
        elif event.source == 'microservice':
            self.sync_to_monolith(event)
```

## 3. Event Bridge

### 3.1 Назначение
Обеспечивает синхронизацию событий между монолитом и микросервисами для поддержания консистентности данных.

### 3.2 Архитектура Event Bridge

#### Event Transformation
```python
# Event transformation service
class EventTransformer:
    def __init__(self):
        self.transformers = {
            'booking_created': self.transform_booking_created,
            'payment_processed': self.transform_payment_processed,
            'driver_status_changed': self.transform_driver_status_changed
        }
    
    def transform_event(self, event):
        """Трансформация события для совместимости"""
        transformer = self.transformers.get(event.type)
        if transformer:
            return transformer(event)
        else:
            return self.transform_generic(event)
    
    def transform_booking_created(self, event):
        """Трансформация события создания бронирования"""
        return {
            'event_type': 'booking_created',
            'event_id': event.id,
            'timestamp': event.timestamp,
            'data': {
                'booking_id': event.booking_id,
                'passenger_id': event.passenger_id,
                'driver_id': event.driver_id,
                'status': event.status,
                'created_at': event.created_at
            },
            'metadata': {
                'source': 'monolith',
                'version': 'v1'
            }
        }
```

#### Event Replay
```python
# Event replay service
class EventReplayService:
    def __init__(self):
        self.event_store = EventStore()
        self.kafka_producer = KafkaProducer()
    
    def replay_events(self, service_name, from_timestamp):
        """Воспроизведение событий для сервиса"""
        events = self.event_store.get_events(
            service_name=service_name,
            from_timestamp=from_timestamp
        )
        
        for event in events:
            try:
                # Отправка события в Kafka
                self.kafka_producer.send('microservice_events', event)
                
                # Логирование
                self.log_replay_event(event)
                
            except Exception as e:
                self.handle_replay_error(e, event)
    
    def replay_for_service(self, service_name):
        """Воспроизведение событий для конкретного сервиса"""
        last_sync = self.get_last_sync_timestamp(service_name)
        self.replay_events(service_name, last_sync)
```

### 3.3 Dead Letter Queue
```python
# Dead letter queue for failed events
class DeadLetterQueue:
    def __init__(self):
        self.failed_events = []
        self.retry_policy = RetryPolicy()
    
    def handle_failed_event(self, event, error):
        """Обработка неудачных событий"""
        failed_event = {
            'event': event,
            'error': str(error),
            'timestamp': datetime.now(),
            'retry_count': 0
        }
        
        self.failed_events.append(failed_event)
        
        # Попытка повторной обработки
        self.retry_event(failed_event)
    
    def retry_event(self, failed_event):
        """Повторная попытка обработки события"""
        if failed_event['retry_count'] < self.retry_policy.max_retries:
            try:
                # Повторная обработка
                self.process_event(failed_event['event'])
                
                # Удаление из очереди неудачных событий
                self.failed_events.remove(failed_event)
                
            except Exception as e:
                # Увеличение счетчика попыток
                failed_event['retry_count'] += 1
                self.handle_failed_event(failed_event['event'], e)
```

## 4. Circuit Breaker Pattern

### 4.1 Назначение
Автоматическое переключение на монолит при недоступности микросервиса.

### 4.2 Реализация Circuit Breaker

#### Основной класс
```python
# Circuit breaker implementation
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60, retry_timeout=30):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.retry_timeout = retry_timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
        self.metrics = CircuitBreakerMetrics()
    
    def call_service(self, service_func, fallback_func, *args, **kwargs):
        """Вызов сервиса с fallback механизмом"""
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
            else:
                return fallback_func(*args, **kwargs)
        
        try:
            result = service_func(*args, **kwargs)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            return fallback_func(*args, **kwargs)
    
    def on_success(self):
        """Обработка успешного вызова"""
        self.failure_count = 0
        self.state = 'CLOSED'
        self.metrics.record_success()
    
    def on_failure(self):
        """Обработка неудачного вызова"""
        self.failure_count += 1
        self.last_failure_time = time.time()
        
        if self.failure_count >= self.failure_threshold:
            self.state = 'OPEN'
        
        self.metrics.record_failure()
```

#### Health Check интеграция
```python
# Health check integration
class HealthChecker:
    def __init__(self):
        self.health_endpoints = {
            'booking_service': 'http://booking-service:8080/health',
            'payment_service': 'http://payment-service:8080/health',
            'driver_service': 'http://driver-service:8080/health'
        }
        self.health_cache = {}
        self.cache_ttl = 30  # seconds
    
    def is_healthy(self, service_name):
        """Проверка здоровья сервиса"""
        if service_name in self.health_cache:
            cached_health = self.health_cache[service_name]
            if time.time() - cached_health['timestamp'] < self.cache_ttl:
                return cached_health['healthy']
        
        # Проверка здоровья
        endpoint = self.health_endpoints.get(service_name)
        if not endpoint:
            return False
        
        try:
            response = requests.get(endpoint, timeout=5)
            healthy = response.status_code == 200
            
            # Кэширование результата
            self.health_cache[service_name] = {
                'healthy': healthy,
                'timestamp': time.time()
            }
            
            return healthy
        except Exception:
            return False
```

## 5. Feature Flags

### 5.1 Назначение
Управление функциональностью без деплоя для постепенного переключения трафика.

### 5.2 Реализация Feature Flags

#### Основной сервис
```python
# Feature flag service
class FeatureFlagService:
    def __init__(self):
        self.flags = {
            'use_microservice_booking': {
                'enabled': False,
                'rollout_percentage': 0,
                'user_groups': [],
                'regions': []
            },
            'use_microservice_payment': {
                'enabled': False,
                'rollout_percentage': 0,
                'user_groups': [],
                'regions': []
            },
            'use_microservice_driver': {
                'enabled': False,
                'rollout_percentage': 0,
                'user_groups': [],
                'regions': []
            }
        }
        self.config_service = ConfigurationService()
    
    def is_enabled(self, flag_name, user_id=None, region=None):
        """Проверка включенности feature flag"""
        flag = self.flags.get(flag_name)
        if not flag:
            return False
        
        if not flag['enabled']:
            return False
        
        # Проверка по регионам
        if region and flag['regions']:
            if region not in flag['regions']:
                return False
        
        # Проверка по группам пользователей
        if user_id and flag['user_groups']:
            user_group = self.get_user_group(user_id)
            if user_group not in flag['user_groups']:
                return False
        
        # Проверка по проценту rollout
        if flag['rollout_percentage'] < 100:
            if user_id:
                hash_value = hash(f"{flag_name}:{user_id}")
                if hash_value % 100 >= flag['rollout_percentage']:
                    return False
        
        return True
    
    def update_flag(self, flag_name, config):
        """Обновление конфигурации feature flag"""
        if flag_name in self.flags:
            self.flags[flag_name].update(config)
            self.config_service.update_flag(flag_name, config)
```

#### A/B тестирование
```python
# A/B testing implementation
class ABTestingService:
    def __init__(self):
        self.experiments = {}
        self.metrics_collector = MetricsCollector()
    
    def create_experiment(self, experiment_name, variants):
        """Создание A/B эксперимента"""
        experiment = {
            'name': experiment_name,
            'variants': variants,
            'traffic_allocation': {},
            'start_date': datetime.now(),
            'end_date': None,
            'status': 'active'
        }
        
        self.experiments[experiment_name] = experiment
        return experiment
    
    def get_variant(self, experiment_name, user_id):
        """Получение варианта для пользователя"""
        experiment = self.experiments.get(experiment_name)
        if not experiment or experiment['status'] != 'active':
            return 'control'
        
        # Определение варианта на основе user_id
        hash_value = hash(f"{experiment_name}:{user_id}")
        variant_index = hash_value % len(experiment['variants'])
        
        return experiment['variants'][variant_index]
    
    def track_conversion(self, experiment_name, user_id, variant, conversion_event):
        """Отслеживание конверсии"""
        self.metrics_collector.record_conversion(
            experiment_name, user_id, variant, conversion_event
        )
```

## 6. Gradual Traffic Shifting

### 6.1 Назначение
Постепенное переключение трафика с монолита на микросервисы.

### 6.2 Реализация постепенного переключения

#### Traffic Router
```python
# Traffic routing service
class TrafficRouter:
    def __init__(self):
        self.routing_rules = {
            'booking_service': {
                'microservice_percentage': 0,
                'monolith_percentage': 100,
                'user_segments': [],
                'regions': []
            }
        }
        self.load_balancer = LoadBalancer()
    
    def route_request(self, request, service_name):
        """Маршрутизация запроса"""
        routing_rule = self.routing_rules.get(service_name)
        if not routing_rule:
            return self.route_to_monolith(request)
        
        # Определение маршрута
        route = self.determine_route(request, routing_rule)
        
        if route == 'microservice':
            return self.route_to_microservice(request, service_name)
        else:
            return self.route_to_monolith(request)
    
    def determine_route(self, request, routing_rule):
        """Определение маршрута для запроса"""
        # Проверка по регионам
        region = request.headers.get('X-Region')
        if region and routing_rule['regions']:
            if region not in routing_rule['regions']:
                return 'monolith'
        
        # Проверка по сегментам пользователей
        user_id = request.headers.get('X-User-ID')
        if user_id and routing_rule['user_segments']:
            user_segment = self.get_user_segment(user_id)
            if user_segment not in routing_rule['user_segments']:
                return 'monolith'
        
        # Проверка по проценту трафика
        if routing_rule['microservice_percentage'] < 100:
            if user_id:
                hash_value = hash(f"{user_id}:{routing_rule}")
                if hash_value % 100 >= routing_rule['microservice_percentage']:
                    return 'monolith'
        
        return 'microservice'
```

#### Rollout Manager
```python
# Rollout management service
class RolloutManager:
    def __init__(self):
        self.rollout_plans = {}
        self.metrics_monitor = MetricsMonitor()
        self.alert_manager = AlertManager()
    
    def create_rollout_plan(self, service_name, plan):
        """Создание плана rollout"""
        rollout_plan = {
            'service_name': service_name,
            'stages': plan['stages'],
            'current_stage': 0,
            'rollback_thresholds': plan['rollback_thresholds'],
            'status': 'pending'
        }
        
        self.rollout_plans[service_name] = rollout_plan
        return rollout_plan
    
    def execute_rollout_stage(self, service_name):
        """Выполнение этапа rollout"""
        plan = self.rollout_plans.get(service_name)
        if not plan or plan['status'] != 'active':
            return
        
        current_stage = plan['current_stage']
        if current_stage >= len(plan['stages']):
            plan['status'] = 'completed'
            return
        
        stage = plan['stages'][current_stage]
        
        # Обновление процента трафика
        self.update_traffic_percentage(service_name, stage['percentage'])
        
        # Мониторинг метрик
        self.monitor_stage_metrics(service_name, stage)
        
        # Проверка на необходимость rollback
        if self.should_rollback(service_name, stage):
            self.rollback_stage(service_name)
            return
        
        # Переход к следующему этапу
        plan['current_stage'] += 1
    
    def should_rollback(self, service_name, stage):
        """Проверка необходимости rollback"""
        thresholds = stage.get('rollback_thresholds', {})
        
        # Проверка error rate
        error_rate = self.metrics_monitor.get_error_rate(service_name)
        if error_rate > thresholds.get('max_error_rate', 0.01):
            return True
        
        # Проверка response time
        response_time = self.metrics_monitor.get_response_time(service_name)
        if response_time > thresholds.get('max_response_time', 1000):
            return True
        
        # Проверка availability
        availability = self.metrics_monitor.get_availability(service_name)
        if availability < thresholds.get('min_availability', 0.99):
            return True
        
        return False
```

## 7. Monitoring и Alerting

### 7.1 Назначение
Мониторинг состояния системы и автоматическое оповещение о проблемах.

### 7.2 Реализация мониторинга

#### Health Check Service
```python
# Health check service
class HealthCheckService:
    def __init__(self):
        self.checks = {
            'database': self.check_database,
            'external_api': self.check_external_api,
            'kafka': self.check_kafka,
            'redis': self.check_redis
        }
        self.health_status = {}
    
    def run_health_checks(self):
        """Запуск всех health checks"""
        for check_name, check_func in self.checks.items():
            try:
                result = check_func()
                self.health_status[check_name] = {
                    'status': 'healthy' if result else 'unhealthy',
                    'timestamp': datetime.now(),
                    'details': result
                }
            except Exception as e:
                self.health_status[check_name] = {
                    'status': 'unhealthy',
                    'timestamp': datetime.now(),
                    'error': str(e)
                }
    
    def check_database(self):
        """Проверка состояния базы данных"""
        try:
            # Проверка подключения к БД
            connection = self.get_db_connection()
            cursor = connection.cursor()
            cursor.execute("SELECT 1")
            result = cursor.fetchone()
            cursor.close()
            connection.close()
            
            return result[0] == 1
        except Exception:
            return False
    
    def check_external_api(self):
        """Проверка внешних API"""
        try:
            # Проверка доступности внешних API
            response = requests.get('https://api.yandex.ru/maps', timeout=5)
            return response.status_code == 200
        except Exception:
            return False
```

#### Alert Manager
```python
# Alert management service
class AlertManager:
    def __init__(self):
        self.alert_rules = {}
        self.notification_channels = {
            'email': EmailNotifier(),
            'slack': SlackNotifier(),
            'pagerduty': PagerDutyNotifier()
        }
    
    def create_alert_rule(self, rule_name, conditions, actions):
        """Создание правила алерта"""
        alert_rule = {
            'name': rule_name,
            'conditions': conditions,
            'actions': actions,
            'enabled': True,
            'created_at': datetime.now()
        }
        
        self.alert_rules[rule_name] = alert_rule
        return alert_rule
    
    def evaluate_alerts(self, metrics):
        """Оценка условий алертов"""
        for rule_name, rule in self.alert_rules.items():
            if not rule['enabled']:
                continue
            
            if self.evaluate_conditions(rule['conditions'], metrics):
                self.trigger_alert(rule_name, rule['actions'])
    
    def evaluate_conditions(self, conditions, metrics):
        """Оценка условий алерта"""
        for condition in conditions:
            metric_name = condition['metric']
            operator = condition['operator']
            threshold = condition['threshold']
            
            current_value = metrics.get(metric_name)
            if current_value is None:
                continue
            
            if not self.compare_values(current_value, operator, threshold):
                return False
        
        return True
    
    def trigger_alert(self, rule_name, actions):
        """Срабатывание алерта"""
        for action in actions:
            channel = action['channel']
            message = action['message']
            
            notifier = self.notification_channels.get(channel)
            if notifier:
                notifier.send_notification(message)
```

## 8. Rollback механизмы

### 8.1 Назначение
Быстрый откат к предыдущему состоянию при возникновении проблем.

### 8.2 Реализация rollback

#### Rollback Manager
```python
# Rollback management service
class RollbackManager:
    def __init__(self):
        self.rollback_points = {}
        self.config_backup = ConfigBackup()
        self.data_backup = DataBackup()
    
    def create_rollback_point(self, service_name, description):
        """Создание точки отката"""
        rollback_point = {
            'service_name': service_name,
            'description': description,
            'timestamp': datetime.now(),
            'config_snapshot': self.config_backup.create_snapshot(service_name),
            'data_snapshot': self.data_backup.create_snapshot(service_name),
            'deployment_version': self.get_current_version(service_name)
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
            # Откат конфигурации
            self.config_backup.restore_snapshot(
                service_name, 
                rollback_point['config_snapshot']
            )
            
            # Откат данных
            self.data_backup.restore_snapshot(
                service_name, 
                rollback_point['data_snapshot']
            )
            
            # Откат версии деплоя
            self.rollback_deployment(
                service_name, 
                rollback_point['deployment_version']
            )
            
            # Логирование отката
            self.log_rollback(rollback_id, 'success')
            
        except Exception as e:
            self.log_rollback(rollback_id, 'failed', str(e))
            raise
```

## Заключение

Представленные механизмы обеспечения обратной совместимости обеспечивают:

1. **Непрерывность бизнеса** - пользователи не ощущают переход
2. **Минимизацию рисков** - возможность быстрого отката
3. **Постепенную миграцию** - контролируемое переключение трафика
4. **Мониторинг и контроль** - полная видимость процесса
5. **Гибкость** - возможность адаптации под изменения

Ключевые принципы:
- **Safety first** - безопасность превыше всего
- **Gradual approach** - постепенный подход к изменениям
- **Monitoring driven** - решения на основе данных
- **Team readiness** - готовность команд к изменениям
- **Rollback capability** - всегда есть план отката
