# Архитектура событийной платформы GoFuture

## Обзор

Для обработки более 500 тысяч конкурентных поездок и реализации динамического ценообразования в реальном времени проектируется распределённая событийная архитектура на базе Apache Kafka с использованием доменных событий и паттернов Saga.

## Доменные события

### Основные события системы

#### Booking Domain Events
- **BookingCreated** - создание нового бронирования
- **BookingConfirmed** - подтверждение бронирования водителем
- **BookingCancelled** - отмена бронирования
- **BookingCompleted** - завершение поездки
- **BookingExpired** - истечение времени ожидания бронирования

#### Driver Domain Events
- **DriverLocationUpdated** - обновление местоположения водителя
- **DriverStatusChanged** - изменение статуса водителя (online/offline/busy)
- **DriverAssigned** - назначение водителя на поездку
- **DriverArrived** - прибытие водителя к пассажиру
- **DriverStartedTrip** - начало поездки водителем

#### Pricing Domain Events
- **PriceCalculated** - расчёт цены поездки
- **PriceUpdated** - обновление цены в реальном времени
- **SurgePricingActivated** - активация повышенного тарифа
- **SurgePricingDeactivated** - деактивация повышенного тарифа

#### Payment Domain Events
- **PaymentInitiated** - инициация платежа
- **PaymentCompleted** - успешное завершение платежа
- **PaymentFailed** - неудачный платёж
- **PaymentRefunded** - возврат средств

#### Payout Domain Events
- **PayoutCalculated** - расчёт выплаты водителю
- **PayoutInitiated** - инициация выплаты
- **PayoutCompleted** - успешная выплата
- **PayoutFailed** - неудачная выплата

#### Geography Domain Events
- **ZoneEntered** - вход в географическую зону
- **ZoneExited** - выход из географической зоны
- **RouteCalculated** - расчёт маршрута
- **TrafficUpdated** - обновление данных о трафике

#### Notification Domain Events
- **NotificationSent** - отправка уведомления
- **NotificationDelivered** - доставка уведомления
- **NotificationFailed** - неудачная отправка

#### Fraud Domain Events
- **FraudCheckInitiated** - инициация проверки на мошенничество
- **FraudDetected** - обнаружение мошенничества
- **FraudCleared** - очистка от подозрений

#### Analytics Domain Events
- **TripAnalyticsCalculated** - расчёт аналитики поездки
- **DemandForecastUpdated** - обновление прогноза спроса
- **PerformanceMetricsUpdated** - обновление метрик производительности

## Схема топиков Kafka

### Партиционирование по регионам

Топики организованы по географическим регионам для обеспечения низкой латентности и соответствия локальным требованиям:

#### Основные топики по регионам
- `booking-events-{region}` (например: booking-events-eu-west, booking-events-ap-southeast)
- `driver-events-{region}`
- `pricing-events-{region}`
- `payment-events-{region}`
- `payout-events-{region}`
- `geography-events-{region}`
- `notification-events-{region}`
- `fraud-events-{region}`
- `analytics-events-{region}`

#### Глобальные топики
- `global-analytics-events` - для кросс-региональной аналитики
- `global-fraud-events` - для глобального мониторинга мошенничества
- `global-audit-events` - для аудита и соответствия требованиям

### Стратегия партиционирования

#### По ключу партиционирования
- **Booking Events**: `booking_id` - обеспечивает порядок событий для конкретного бронирования
- **Driver Events**: `driver_id` - группирует события по водителю
- **Pricing Events**: `zone_id` - группирует события по географическим зонам
- **Payment Events**: `payment_id` - обеспечивает порядок платежных операций
- **Geography Events**: `zone_id` - группирует события по зонам

#### По времени
- События с временными метками для аналитики и мониторинга
- Retention policy: 7 дней для операционных событий, 30 дней для аналитических

## Потребители событий

### Apache Kafka Streams

#### Real-time Processing Streams
- **BookingStateProcessor** - поддержание состояния бронирований
- **DriverLocationProcessor** - обработка обновлений местоположения
- **PricingCalculator** - расчёт динамических цен в реальном времени
- **FraudDetector** - обнаружение мошенничества в реальном времени

#### Windowed Aggregations
- **DemandAggregator** - агрегация спроса по зонам (окна 5 минут)
- **SupplyAggregator** - агрегация предложения водителей (окна 5 минут)
- **PerformanceMetricsAggregator** - метрики производительности (окна 1 минута)

### Apache Flink

#### Complex Event Processing
- **TripCompletionProcessor** - обработка завершения поездок
- **SurgePricingProcessor** - логика активации повышенных тарифов
- **DriverOptimizationProcessor** - оптимизация распределения водителей

#### Machine Learning Pipelines
- **DemandForecastingPipeline** - прогнозирование спроса
- **FraudDetectionPipeline** - ML-модели для обнаружения мошенничества
- **RouteOptimizationPipeline** - оптимизация маршрутов

## Паттерн Saga

### Выбранный тип: Orchestration Saga

Для обеспечения консистентности данных в распределённой системе используется Orchestration Saga с центральным координатором.

#### Saga для процесса бронирования (BookingSaga)

**Этапы Saga:**
1. **CreateBooking** - создание бронирования
2. **CalculatePrice** - расчёт цены
3. **FindDriver** - поиск водителя
4. **ProcessPayment** - обработка платежа
5. **SendNotifications** - отправка уведомлений

**События Saga:**
- `BookingSagaStarted`
- `BookingSagaStepCompleted`
- `BookingSagaStepFailed`
- `BookingSagaCompleted`
- `BookingSagaCompensated`

#### Saga для процесса выплат (PayoutSaga)

**Этапы Saga:**
1. **CalculatePayout** - расчёт выплаты
2. **ValidateDriver** - валидация водителя
3. **ProcessBankTransfer** - банковский перевод
4. **UpdateDriverBalance** - обновление баланса
5. **SendPayoutNotification** - уведомление о выплате

**События Saga:**
- `PayoutSagaStarted`
- `PayoutSagaStepCompleted`
- `PayoutSagaStepFailed`
- `PayoutSagaCompleted`
- `PayoutSagaCompensated`

## Механизмы обеспечения надёжной доставки

### At-Least-Once Delivery
- Включение `acks=all` для критических событий
- Retry механизм с экспоненциальной задержкой
- Dead Letter Queues для проблемных сообщений

### Idempotency
- Уникальные идентификаторы событий (event_id)
- Проверка дубликатов на уровне потребителей
- Состояние обработки в Redis

### Ordering Guarantees
- Партиционирование по ключу для обеспечения порядка
- Sequence numbers для событий в рамках одной сущности
- Watermarking для обработки поздних событий

### Monitoring и Alerting
- Метрики пропускной способности топиков
- Мониторинг lag потребителей
- Алерты на превышение latency
- Health checks для всех компонентов

## Производительность и масштабирование

### Целевые показатели
- **Throughput**: 1M+ событий в секунду
- **Latency**: < 100ms для критических событий
- **Availability**: 99.95% для событийной платформы
- **Consistency**: Eventual consistency для аналитических событий, Strong consistency для финансовых операций

### Стратегия масштабирования
- Горизонтальное масштабирование Kafka кластера
- Автоматическое масштабирование потребителей
- Региональное распределение для снижения latency
- Кэширование часто используемых данных в Redis
