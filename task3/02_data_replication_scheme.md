# Схема репликации данных между регионами

## Архитектура репликации

### Типы данных и стратегии репликации

#### 1. Критические бизнес-данные (Master-Slave с автоматическим failover)
**Компоненты:**
- Booking Service DB
- Payment Service DB
- Driver Service DB
- Identity Service DB

**Стратегия:**
- **Primary Region**: Сингапур (для Азии) / Сан-Паулу (для Южной Америки)
- **Secondary Region**: Токио (для Азии) / Сантьяго (для Южной Америки)
- **Tertiary Region**: Франкфурт (глобальный резерв)

**Репликация:**
- Синхронная репликация в secondary регион (< 1 секунда)
- Асинхронная репликация в tertiary регион (< 5 секунд)
- Автоматический failover при отказе primary региона

#### 2. Операционные данные (Multi-Master с конфликт-резолюцией)
**Компоненты:**
- Pricing Service DB
- Geography Service DB
- Notification Service DB

**Стратегия:**
- Multi-master репликация между всеми регионами
- Conflict resolution через timestamp и region priority
- Eventual consistency с максимальной задержкой 10 секунд

#### 3. Аналитические данные (Batch репликация)
**Компоненты:**
- Analytics Service DB (ClickHouse)
- Audit Service DB

**Стратегия:**
- Ежедневная batch репликация в центральный регион (Франкфурт)
- Локальная аналитика в каждом регионе
- Глобальная аналитика в центральном регионе

#### 4. Кэш-данные (Redis Cluster)
**Компоненты:**
- Redis Cache

**Стратегия:**
- Redis Cluster с репликацией между регионами
- Автоматическое переключение при отказе узла
- TTL-based синхронизация критических данных

## Диаграмма репликации

```mermaid
graph TB
    subgraph "Asia Pacific"
        SG[Singapore Primary]
        TK[Tokyo Secondary]
        SY[Sydney Tertiary]
    end
    
    subgraph "South America"
        SP[São Paulo Primary]
        ST[Santiago Secondary]
    end
    
    subgraph "Global Reserve"
        FR[Frankfurt Global]
        VA[Virginia Backup]
    end
    
    subgraph "Data Types"
        CRIT[Critical Data<br/>Master-Slave]
        OPS[Operational Data<br/>Multi-Master]
        ANAL[Analytics Data<br/>Batch Sync]
        CACHE[Cache Data<br/>Redis Cluster]
    end
    
    SG -->|Sync Replication| TK
    SG -->|Async Replication| FR
    TK -->|Async Replication| FR
    
    SP -->|Sync Replication| ST
    SP -->|Async Replication| FR
    ST -->|Async Replication| FR
    
    FR -->|Backup| VA
    
    SG -.->|Multi-Master| SP
    SG -.->|Multi-Master| ST
    SP -.->|Multi-Master| TK
    
    SG -->|Daily Batch| FR
    SP -->|Daily Batch| FR
    TK -->|Daily Batch| FR
    ST -->|Daily Batch| FR
    SY -->|Daily Batch| FR
```

## Детальная схема репликации по сервисам

### Booking Service
```
Primary: Singapore
├── Secondary: Tokyo (Sync, < 1s)
├── Tertiary: Frankfurt (Async, < 5s)
└── Backup: Virginia (Daily)

Primary: São Paulo
├── Secondary: Santiago (Sync, < 1s)
├── Tertiary: Frankfurt (Async, < 5s)
└── Backup: Virginia (Daily)
```

### Payment Service
```
Primary: Singapore
├── Secondary: Tokyo (Sync, < 1s)
├── Tertiary: Frankfurt (Async, < 5s)
└── Backup: Virginia (Daily)

Primary: São Paulo
├── Secondary: Santiago (Sync, < 1s)
├── Tertiary: Frankfurt (Async, < 5s)
└── Backup: Virginia (Daily)
```

### Pricing Service (Multi-Master)
```
All Regions: Multi-Master
├── Singapore ↔ Tokyo ↔ Sydney
├── São Paulo ↔ Santiago
└── Global Sync: Frankfurt (Conflict Resolution)
```

### Geography Service (Multi-Master)
```
All Regions: Multi-Master
├── Singapore ↔ Tokyo ↔ Sydney
├── São Paulo ↔ Santiago
└── Global Sync: Frankfurt (Conflict Resolution)
```

## Механизмы обеспечения консистентности

### 1. Синхронная репликация
**Использование:**
- Критические транзакции (платежи, бронирования)
- Данные пользователей (Identity Service)

**Технологии:**
- PostgreSQL Streaming Replication
- WAL (Write-Ahead Log) репликация
- Автоматический failover через Patroni

**SLA:**
- RPO (Recovery Point Objective): 0 секунд
- RTO (Recovery Time Objective): < 30 секунд

### 2. Асинхронная репликация
**Использование:**
- Резервные копии
- Аналитические данные
- Не критичные операции

**Технологии:**
- PostgreSQL Logical Replication
- Kafka Connect для cross-region
- Custom replication scripts

**SLA:**
- RPO: < 5 секунд
- RTO: < 5 минут

### 3. Multi-Master репликация
**Использование:**
- Операционные данные (цены, геоданные)
- Данные с высокой частотой обновлений

**Технологии:**
- PostgreSQL BDR (Bi-directional Replication)
- Conflict resolution через timestamps
- Event sourcing для аудита

**SLA:**
- Eventual consistency: < 10 секунд
- Conflict resolution: < 1 секунда

## Мониторинг репликации

### Метрики репликации
- **Lag Time**: Задержка репликации между регионами
- **Replication Status**: Статус каждого репликационного канала
- **Conflict Rate**: Количество конфликтов в multi-master
- **Failover Time**: Время переключения при отказе

### Алерты
- Replication lag > 5 секунд
- Replication channel down
- High conflict rate in multi-master
- Failover triggered

### Дашборды
- Global replication status
- Regional data consistency
- Replication performance metrics
- Failover readiness

## План восстановления

### Автоматическое переключение
1. **Detection**: Мониторинг health checks каждые 5 секунд
2. **Decision**: Автоматическое переключение при недоступности > 30 секунд
3. **Promotion**: Продвижение secondary в primary
4. **Routing**: Обновление DNS и load balancer конфигурации
5. **Notification**: Уведомление команды SRE

### Ручное переключение
1. **Assessment**: Оценка ситуации командой SRE
2. **Decision**: Принятие решения о переключении
3. **Execution**: Выполнение переключения через runbook
4. **Verification**: Проверка работоспособности
5. **Communication**: Уведомление заинтересованных сторон

## Безопасность репликации

### Шифрование
- **In Transit**: TLS 1.3 для всех соединений репликации
- **At Rest**: AES-256 для данных в базе
- **Keys**: AWS KMS для управления ключами

### Аутентификация
- Mutual TLS (mTLS) между регионами
- Certificate-based authentication
- Regular rotation of certificates

### Аудит
- Логирование всех операций репликации
- Мониторинг доступа к данным
- Compliance reporting

## Производительность

### Оптимизация
- Compression для cross-region трафика
- Dedicated replication networks
- Batch processing для аналитических данных

### Мониторинг производительности
- Network latency между регионами
- Replication throughput
- Resource utilization

## Соответствие регуляторным требованиям

### GDPR (Европа)
- Data residency в соответствующих регионах
- Right to be forgotten через все реплики
- Data portability между регионами

### LGPD (Бразилия)
- Локальное хранение данных в Бразилии
- Контроль доступа к персональным данным
- Аудит операций с данными

### PDPA (Сингапур)
- Purpose limitation для репликации
- Data minimization
- Consent management

## Заключение

Предложенная схема репликации обеспечивает:
- **Высокую доступность** через множественные копии данных
- **Низкую задержку** через локальные реплики
- **Консистентность данных** через различные стратегии репликации
- **Безопасность** через шифрование и аутентификацию
- **Соответствие регуляторным требованиям** в каждом регионе
- **Мониторинг и observability** для управления репликацией
