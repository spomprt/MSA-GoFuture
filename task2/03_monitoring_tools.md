# Инструменты мониторинга событийной платформы

## Выбранные инструменты мониторинга

### Основной стек мониторинга

#### 1. Prometheus + Grafana Stack
**Prometheus** - сбор и хранение метрик
- Временные ряды метрик
- PromQL для запросов
- Service discovery
- Alerting rules

**Grafana** - визуализация и дашборды
- Rich dashboards
- Alerting integration
- Multi-data source support
- Custom visualizations

#### 2. Jaeger - Distributed Tracing
- End-to-end tracing запросов
- Performance bottleneck identification
- Service dependency mapping
- Latency analysis

#### 3. Loki + Promtail - Log Aggregation
**Loki** - log aggregation system
- LogQL для запросов логов
- Label-based indexing
- Integration с Grafana

**Promtail** - log shipping agent
- Automatic service discovery
- Log parsing и enrichment
- Multi-tenant support

#### 4. Alertmanager - Alert Management
- Alert routing и grouping
- Inhibition rules
- Silence management
- Multi-channel notifications

### Специализированные инструменты

#### 5. Kafka Manager / Confluent Control Center
- Kafka cluster monitoring
- Topic и partition management
- Consumer group monitoring
- Performance metrics

#### 6. Flink Web UI + Flink Metrics
- Flink job monitoring
- Checkpoint monitoring
- Backpressure detection
- Resource utilization

#### 7. Redis Insight / Redis Monitoring
- Cache performance monitoring
- Memory usage tracking
- Hit/miss ratios
- Connection monitoring

#### 8. PostgreSQL Monitoring (pg_stat_statements)
- Query performance monitoring
- Connection pool monitoring
- Database health metrics
- Slow query detection

## Интеграция в архитектуру

### Сбор метрик

#### Application Metrics
```yaml
# Prometheus configuration для микросервисов
scrape_configs:
  - job_name: 'booking-service'
    static_configs:
      - targets: ['booking-service:8080']
    metrics_path: '/metrics'
    scrape_interval: 15s
    
  - job_name: 'driver-service'
    static_configs:
      - targets: ['driver-service:8080']
    metrics_path: '/metrics'
    scrape_interval: 15s
```

#### Kafka Metrics
```yaml
# Kafka JMX metrics через JMX Exporter
- job_name: 'kafka-brokers'
  static_configs:
    - targets: ['kafka-broker-1:9092', 'kafka-broker-2:9092']
  metrics_path: '/metrics'
  scrape_interval: 30s
```

#### Infrastructure Metrics
```yaml
# Node Exporter для системных метрик
- job_name: 'node-exporter'
  static_configs:
    - targets: ['node-exporter:9100']
  scrape_interval: 15s
```

### Tracing Configuration

#### Jaeger Configuration
```yaml
# jaeger-config.yaml
sampling:
  type: "probabilistic"
  param: 0.1  # 10% sampling rate

collector:
  grpc:
    host-port: ":14250"
  http:
    host-port: ":14268"

agent:
  grpc:
    host-port: ":14250"
  http:
    host-port: ":14268"
```

#### Service Mesh Integration
```yaml
# Istio tracing configuration
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  values:
    global:
      proxy:
        tracer: jaeger
      tracing:
        enabled: true
        jaeger:
          address: jaeger-collector.istio-system.svc.cluster.local
```

### Log Aggregation

#### Loki Configuration
```yaml
# loki-config.yaml
auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    address: 127.0.0.1
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
    final_sleep: 0s
  chunk_idle_period: 5m
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 168h

storage_config:
  boltdb:
    directory: /tmp/loki/index
  filesystem:
    directory: /tmp/loki/chunks

limits_config:
  enforce_metric_name: false
  reject_old_samples: true
  reject_old_samples_max_age: 168h
```

#### Promtail Configuration
```yaml
# promtail-config.yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: containers
    static_configs:
      - targets:
          - localhost
        labels:
          job: containerlogs
          __path__: /var/log/containers/*.log

    pipeline_stages:
      - json:
          expressions:
            output: log
            stream: stream
            attrs:
      - json:
          expressions:
            tag:
          source: attrs
      - regex:
          expression: (?P<container_name>(?:[^|]*))\|
          source: tag
      - timestamp:
          format: RFC3339Nano
          source: time
      - labels:
          stream:
          container_name:
```

## Дашборды Grafana

### Kafka Platform Dashboard

#### Key Panels
1. **Kafka Cluster Health**
   - Broker status
   - Partition count
   - Under-replicated partitions
   - Controller status

2. **Topic Performance**
   - Messages per second
   - Bytes per second
   - Partition distribution
   - Retention metrics

3. **Consumer Groups**
   - Consumer lag
   - Consumer throughput
   - Group status
   - Partition assignment

4. **Producer Performance**
   - Producer throughput
   - Producer latency
   - Error rates
   - Retry patterns

### Saga Orchestration Dashboard

#### Key Panels
1. **Saga Execution Metrics**
   - Active sagas count
   - Completed sagas rate
   - Failed sagas rate
   - Average execution time

2. **Saga Step Performance**
   - Step duration distribution
   - Step success rate
   - Compensation rate
   - Timeout rate

3. **Saga Types Breakdown**
   - BookingSaga metrics
   - PayoutSaga metrics
   - Performance by saga type
   - Error patterns

### Cross-Regional Dashboard

#### Key Panels
1. **Regional Performance**
   - Latency between regions
   - Throughput by region
   - Error rates by region
   - Availability by region

2. **Data Consistency**
   - Cross-region sync latency
   - Consistency check results
   - Event replication lag
   - Data drift detection

3. **Regional Health**
   - Service status by region
   - Resource utilization
   - Network connectivity
   - Disaster recovery status

### Business Metrics Dashboard

#### Key Panels
1. **Trip Analytics**
   - Trips per minute
   - Success rate
   - Average trip duration
   - Geographic distribution

2. **Driver Performance**
   - Active drivers count
   - Response time distribution
   - Assignment success rate
   - Driver utilization

3. **Pricing Dynamics**
   - Price calculation latency
   - Surge pricing zones
   - Price update frequency
   - Revenue impact

4. **Payment Processing**
   - Payment success rate
   - Processing time
   - Failure analysis
   - Refund metrics

## Alerting Rules

### Critical Alerts (P0)

#### Kafka Platform
```yaml
# kafka-critical-alerts.yaml
groups:
  - name: kafka-critical
    rules:
      - alert: KafkaBrokerDown
        expr: up{job="kafka-brokers"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Kafka broker is down"
          description: "Kafka broker {{ $labels.instance }} is down for more than 1 minute"

      - alert: KafkaConsumerLagHigh
        expr: kafka_consumer_lag_sum > 10000
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High consumer lag detected"
          description: "Consumer lag is {{ $value }} messages for {{ $labels.topic }}"
```

#### Saga Orchestration
```yaml
# saga-critical-alerts.yaml
groups:
  - name: saga-critical
    rules:
      - alert: SagaExecutionFailure
        expr: rate(saga_failed_total[5m]) > 0.1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "High saga failure rate"
          description: "Saga failure rate is {{ $value }} per second"

      - alert: SagaTimeout
        expr: saga_timeout_total > 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "Saga timeout detected"
          description: "Saga {{ $labels.saga_id }} has timed out"
```

### High Priority Alerts (P1)

#### Performance Alerts
```yaml
# performance-alerts.yaml
groups:
  - name: performance-high
    rules:
      - alert: HighEventProcessingLatency
        expr: histogram_quantile(0.95, event_processing_duration_seconds) > 0.1
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "High event processing latency"
          description: "95th percentile latency is {{ $value }}s"

      - alert: LowThroughput
        expr: rate(kafka_topic_messages_per_second[5m]) < 1000
        for: 10m
        labels:
          severity: high
        annotations:
          summary: "Low message throughput"
          description: "Throughput is {{ $value }} messages/second"
```

## Интеграция с внешними системами

### Notification Channels

#### Slack Integration
```yaml
# alertmanager-slack.yaml
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'slack-notifications'

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'
        channel: '#alerts'
        title: 'GoFuture Event Platform Alert'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
```

#### PagerDuty Integration
```yaml
# alertmanager-pagerduty.yaml
receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_SERVICE_KEY'
        description: '{{ .GroupLabels.alertname }}'
        details:
          summary: '{{ .Annotations.summary }}'
          description: '{{ .Annotations.description }}'
```

### External Monitoring Integration

#### DataDog Integration
```yaml
# datadog-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: datadog-config
data:
  datadog.yaml: |
    api_key: YOUR_DATADOG_API_KEY
    site: datadoghq.com
    logs_enabled: true
    logs_config:
      container_collect_all: true
    apm_config:
      enabled: true
```

#### New Relic Integration
```yaml
# newrelic-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: newrelic-config
data:
  newrelic.yml: |
    license_key: YOUR_NEW_RELIC_LICENSE_KEY
    app_name: GoFuture Event Platform
    distributed_tracing:
      enabled: true
    log_level: info
```

## Автоматизация и самоисцеление

### Auto-scaling Rules

#### Kafka Consumer Scaling
```yaml
# kafka-consumer-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: kafka-consumer-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: kafka-consumer
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Pods
      pods:
        metric:
          name: kafka_consumer_lag
        target:
          type: AverageValue
          averageValue: "1000"
```

#### Flink Job Scaling
```yaml
# flink-job-scaling.yaml
apiVersion: flink.apache.org/v1beta1
kind: FlinkDeployment
metadata:
  name: event-processing-job
spec:
  flinkVersion: "1.17"
  flinkConfiguration:
    taskmanager.numberOfTaskSlots: "4"
    parallelism.default: "4"
  jobManager:
    resource:
      memory: "2048m"
      cpu: 1
  taskManager:
    resource:
      memory: "4096m"
      cpu: 2
  job:
    jarURI: "s3://flink-jars/event-processing-job.jar"
    parallelism: 4
    upgradeMode: stateless
```

### Self-Healing Mechanisms

#### Circuit Breaker Configuration
```yaml
# circuit-breaker-config.yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: booking-service-circuit-breaker
spec:
  host: booking-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRequestsPerConnection: 2
    circuitBreaker:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

#### Health Check Configuration
```yaml
# health-check-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: health-check-config
data:
  health-check.sh: |
    #!/bin/bash
    # Kafka health check
    kafka-topics --bootstrap-server kafka:9092 --list > /dev/null 2>&1
    if [ $? -ne 0 ]; then
      echo "Kafka is unhealthy"
      exit 1
    fi
    
    # Database health check
    pg_isready -h postgres -p 5432 > /dev/null 2>&1
    if [ $? -ne 0 ]; then
      echo "Database is unhealthy"
      exit 1
    fi
    
    echo "All systems healthy"
    exit 0
```

## Безопасность мониторинга

### Access Control
```yaml
# grafana-rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: grafana-service-account
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: grafana-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: grafana-reader-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: grafana-reader
subjects:
  - kind: ServiceAccount
    name: grafana-service-account
    namespace: monitoring
```

### Data Encryption
```yaml
# monitoring-tls.yaml
apiVersion: v1
kind: Secret
metadata:
  name: monitoring-tls
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded-cert>
  tls.key: <base64-encoded-key>
```

## Резервное копирование и восстановление

### Prometheus Backup
```yaml
# prometheus-backup.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: prometheus-backup
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: prom/prometheus:latest
              command:
                - /bin/sh
                - -c
                - |
                  promtool tsdb create-blocks-from openmetrics /prometheus/data /backup/$(date +%Y%m%d)
                  aws s3 sync /backup/ s3://prometheus-backups/
              volumeMounts:
                - name: prometheus-data
                  mountPath: /prometheus/data
                - name: backup-storage
                  mountPath: /backup
          volumes:
            - name: prometheus-data
              persistentVolumeClaim:
                claimName: prometheus-pvc
            - name: backup-storage
              emptyDir: {}
          restartPolicy: OnFailure
```

### Grafana Dashboard Backup
```yaml
# grafana-backup.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: grafana-backup
spec:
  schedule: "0 3 * * *"  # Daily at 3 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: grafana/grafana:latest
              command:
                - /bin/sh
                - -c
                - |
                  curl -H "Authorization: Bearer $GRAFANA_API_KEY" \
                    http://grafana:3000/api/dashboards/home > /backup/dashboards.json
                  aws s3 cp /backup/dashboards.json s3://grafana-backups/
              env:
                - name: GRAFANA_API_KEY
                  valueFrom:
                    secretKeyRef:
                      name: grafana-api-key
                      key: api-key
              volumeMounts:
                - name: backup-storage
                  mountPath: /backup
          volumes:
            - name: backup-storage
              emptyDir: {}
          restartPolicy: OnFailure
```
