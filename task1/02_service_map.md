# Карта сервисов GoFuture - доменные границы

## Обзор архитектуры

Микросервисная архитектура GoFuture основана на принципе Domain-Driven Design (DDD) и соответствует организационной структуре продуктовых команд. Каждый сервис представляет собой автономный домен с четкими границами ответственности.

## Доменные сервисы

### 1. Booking Service (Сервис бронирования)
**Команда**: Booking Team  
**Ответственность**: Управление жизненным циклом поездок

**Основные функции**:
- Создание и управление заказами поездок
- Сопоставление пассажиров с водителями
- Отслеживание статуса поездок
- Управление отменами и изменениями

**API Endpoints**:
- `POST /api/v1/bookings` - Создание заказа
- `GET /api/v1/bookings/{id}` - Получение информации о заказе
- `PUT /api/v1/bookings/{id}/status` - Обновление статуса
- `POST /api/v1/bookings/{id}/cancel` - Отмена заказа

**База данных**: `booking_db` (PostgreSQL)
**Основные таблицы**: bookings, trip_status, booking_history

---

### 2. Driver Service (Сервис водителей)
**Команда**: Driver Team  
**Ответственность**: Управление водителями и их статусом

**Основные функции**:
- Регистрация и верификация водителей
- Управление профилями водителей
- Отслеживание статуса доступности
- Управление документами и лицензиями

**API Endpoints**:
- `POST /api/v1/drivers` - Регистрация водителя
- `GET /api/v1/drivers/{id}` - Получение профиля водителя
- `PUT /api/v1/drivers/{id}/status` - Обновление статуса
- `GET /api/v1/drivers/available` - Поиск доступных водителей

**База данных**: `driver_db` (PostgreSQL)
**Основные таблицы**: drivers, driver_documents, driver_status

---

### 3. Pricing Service (Сервис ценообразования)
**Команда**: Pricing Team  
**Ответственность**: Динамическое ценообразование и расчет стоимости

**Основные функции**:
- Расчет стоимости поездок
- Динамическое ценообразование на основе спроса/предложения
- Управление тарифными планами
- Расчет комиссий и бонусов

**API Endpoints**:
- `POST /api/v1/pricing/calculate` - Расчет стоимости
- `GET /api/v1/pricing/rules` - Получение правил ценообразования
- `PUT /api/v1/pricing/rules` - Обновление правил
- `GET /api/v1/pricing/surge` - Получение коэффициентов повышения цен

**База данных**: `pricing_db` (PostgreSQL)
**Основные таблицы**: pricing_rules, surge_multipliers, fare_history

---

### 4. Payment Service (Сервис платежей)
**Команда**: Payments Team  
**Ответственность**: Обработка платежей от пассажиров

**Основные функции**:
- Обработка платежей от пассажиров
- Интеграция с платежными шлюзами
- Управление способами оплаты
- Обработка возвратов и споров

**API Endpoints**:
- `POST /api/v1/payments/process` - Обработка платежа
- `GET /api/v1/payments/{id}` - Статус платежа
- `POST /api/v1/payments/{id}/refund` - Возврат средств
- `GET /api/v1/payments/methods` - Доступные способы оплаты

**База данных**: `payment_db` (PostgreSQL)
**Основные таблицы**: payments, payment_methods, refunds

---

### 5. Payout Service (Сервис выплат)
**Команда**: Payments Team  
**Ответственность**: Выплаты водителям и партнерам

**Основные функции**:
- Расчет заработка водителей
- Обработка выплат водителям
- Управление балансами
- Интеграция с банковскими API

**API Endpoints**:
- `POST /api/v1/payouts/calculate` - Расчет заработка
- `POST /api/v1/payouts/process` - Обработка выплаты
- `GET /api/v1/payouts/{id}` - Статус выплаты
- `GET /api/v1/payouts/balance` - Текущий баланс

**База данных**: `payout_db` (PostgreSQL)
**Основные таблицы**: payouts, driver_balances, payout_history

---

### 6. Notification Service (Сервис уведомлений)
**Команда**: Notification Team  
**Ответственность**: Управление уведомлениями

**Основные функции**:
- Отправка push-уведомлений
- Управление подписками на уведомления
- Шаблоны сообщений
- Интеграция с внешними сервисами (FCM, APNS, Huawei)

**API Endpoints**:
- `POST /api/v1/notifications/send` - Отправка уведомления
- `POST /api/v1/notifications/subscribe` - Подписка на уведомления
- `GET /api/v1/notifications/history` - История уведомлений
- `PUT /api/v1/notifications/preferences` - Настройки уведомлений

**База данных**: `notification_db` (PostgreSQL)
**Основные таблицы**: notifications, subscriptions, notification_templates

---

### 7. Geography Service (Сервис географии)
**Команда**: Geography Team  
**Ответственность**: Геопоиск и маршрутизация

**Основные функции**:
- Поиск ближайших водителей
- Расчет маршрутов и расстояний
- Управление зонами обслуживания
- Интеграция с картографическими сервисами

**API Endpoints**:
- `POST /api/v1/geography/search-drivers` - Поиск водителей
- `POST /api/v1/geography/route` - Расчет маршрута
- `GET /api/v1/geography/zones` - Зоны обслуживания
- `POST /api/v1/geography/estimate` - Оценка времени/расстояния

**База данных**: `geography_db` (PostgreSQL + Elasticsearch)
**Основные таблицы**: service_zones, routes, driver_locations

---

### 8. Analytics Service (Сервис аналитики)
**Команда**: Analytics Team  
**Ответственность**: Сбор и анализ данных

**Основные функции**:
- Сбор событий и метрик
- Агрегация данных для отчетов
- Бизнес-аналитика
- Интеграция с BI-инструментами

**API Endpoints**:
- `POST /api/v1/analytics/events` - Отправка событий
- `GET /api/v1/analytics/metrics` - Получение метрик
- `GET /api/v1/analytics/reports` - Генерация отчетов
- `GET /api/v1/analytics/dashboard` - Данные для дашбордов

**База данных**: `analytics_db` (ClickHouse)
**Основные таблицы**: events, metrics, reports

---

### 9. Fraud Service (Сервис мошенничества)
**Команда**: Fraud Team  
**Ответственность**: Обнаружение и предотвращение мошенничества

**Основные функции**:
- Анализ транзакций на мошенничество
- ML-модели для детекции фрода
- Управление черными списками
- Интеграция с внешними антифрод системами

**API Endpoints**:
- `POST /api/v1/fraud/analyze` - Анализ на мошенничество
- `GET /api/v1/fraud/risk-score` - Оценка риска
- `POST /api/v1/fraud/blacklist` - Добавление в черный список
- `GET /api/v1/fraud/rules` - Правила детекции

**База данных**: `fraud_db` (PostgreSQL)
**Основные таблицы**: fraud_rules, risk_scores, blacklist

---

## Платформенные сервисы

### 10. Identity Service (Сервис идентификации)
**Команда**: Platform Team  
**Ответственность**: Централизованная аутентификация и авторизация

**Основные функции**:
- Управление пользователями и ролями
- JWT токены и сессии
- OAuth 2.0 / OpenID Connect
- RBAC политики

**API Endpoints**:
- `POST /api/v1/auth/login` - Аутентификация
- `POST /api/v1/auth/refresh` - Обновление токена
- `GET /api/v1/auth/user` - Информация о пользователе
- `POST /api/v1/auth/logout` - Выход из системы

**База данных**: `identity_db` (PostgreSQL)
**Основные таблицы**: users, roles, permissions, sessions

---

### 11. Configuration Service (Сервис конфигурации)
**Команда**: Platform Team  
**Ответственность**: Централизованное управление конфигурацией

**Основные функции**:
- Управление конфигурацией сервисов
- Feature flags
- A/B тестирование
- Динамическое обновление настроек

**API Endpoints**:
- `GET /api/v1/config/{service}` - Конфигурация сервиса
- `PUT /api/v1/config/{service}` - Обновление конфигурации
- `GET /api/v1/config/features` - Feature flags
- `POST /api/v1/config/experiments` - A/B эксперименты

**База данных**: `config_db` (PostgreSQL)
**Основные таблицы**: configurations, feature_flags, experiments

---

### 12. Audit Service (Сервис аудита)
**Команда**: Platform Team  
**Ответственность**: Логирование и аудит операций

**Основные функции**:
- Централизованное логирование
- Аудит пользовательских действий
- Compliance отчеты
- Интеграция с внешними аудит системами

**API Endpoints**:
- `POST /api/v1/audit/log` - Запись события аудита
- `GET /api/v1/audit/events` - Получение событий аудита
- `GET /api/v1/audit/reports` - Генерация отчетов
- `POST /api/v1/audit/search` - Поиск по событиям

**База данных**: `audit_db` (PostgreSQL)
**Основные таблицы**: audit_events, audit_reports, compliance_logs

---

## Межсервисные коммуникации

### Синхронные коммуникации (HTTP/REST)
- **Booking ↔ Driver**: Поиск и назначение водителей
- **Booking ↔ Pricing**: Расчет стоимости поездки
- **Booking ↔ Payment**: Обработка платежей
- **Booking ↔ Geography**: Поиск маршрутов
- **Booking ↔ Fraud**: Проверка на мошенничество
- **Payment ↔ Fraud**: Анализ транзакций
- **Payout ↔ Driver**: Получение данных водителя

### Асинхронные коммуникации (Event-driven)
- **Booking → Notification**: Уведомления о статусе поездки
- **Booking → Analytics**: События для аналитики
- **Payment → Payout**: Триггер выплат водителям
- **Driver → Geography**: Обновление местоположения
- **All Services → Audit**: События аудита

### Event Types
- `BookingCreated`, `BookingCancelled`, `BookingCompleted`
- `DriverStatusChanged`, `DriverLocationUpdated`
- `PaymentProcessed`, `PaymentFailed`
- `PayoutProcessed`, `PayoutFailed`
- `NotificationSent`, `NotificationFailed`
- `FraudDetected`, `RiskScoreUpdated`

## Принципы проектирования

### 1. Domain Boundaries
- Каждый сервис владеет своими данными
- Минимальные зависимости между сервисами
- Четкие API контракты

### 2. Data Consistency
- Eventual consistency для большинства операций
- Strong consistency только для критических операций
- Saga pattern для распределенных транзакций

### 3. Fault Tolerance
- Circuit breaker pattern
- Retry с exponential backoff
- Graceful degradation

### 4. Scalability
- Stateless сервисы
- Horizontal scaling
- Database per service

### 5. Security
- mTLS между сервисами
- JWT токены для аутентификации
- RBAC для авторизации
- Audit logging всех операций
