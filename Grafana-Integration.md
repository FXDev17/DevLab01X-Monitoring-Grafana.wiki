# 📊 Grafana Cloud Integration with AWS Observability Stack

Welcome to the documentation for how I integrated **Grafana Cloud** into my AWS observability setup. This includes:
- **Loki** for centralized logging
- **Tempo** for distributed tracing
- **CloudWatch** for AWS-native metrics

---

## 🧬 Architecture Flow

```mermaid
flowchart LR
  A[API Gateway] --> B[Lambda]
  B --> C[DynamoDB]
  B --> D[CloudWatch Logs] --> E[Loki]
  B --> F[X-Ray] --> G[OTel Collector] --> H[Tempo]
  B --> I[CloudWatch Metrics] --> J[Grafana]
  C --> J
  E --> J
  H --> J
```


---

> ⚠️ This guide is specifically for **Grafana Cloud**. I do not self-host Loki or Tempo.

---

## 🪵 Sending Logs to Grafana Cloud Loki (from Lambda)

### 🔁 Method: Lambda → Loki HTTP API

#### 🔧 Step 1: Add Loki SDK to Lambda

```python
from loguru import logger
from grafana_loki import LokiHandler

loki_handler = LokiHandler(
    url="https://logs-prod-us-central1.grafana.net/loki/api/v1/push",
    tags={"application": "api_funct"},
    headers={"Authorization": "Bearer <GRAFANA_CLOUD_API_KEY>"}
)
logger.add(loki_handler)

def lambda_handler(event, context):
    logger.info(f"Request received: {event['path']}")
    # Your logic here
```

#### 🔒 Step 2: Ensure Internet Access

Because I'm using Grafana Cloud, the Lambda function must have:
- Internet access via public subnet, or
- NAT gateway if running in a private subnet

---

## 🔍 Sending Traces to Grafana Cloud Tempo

### 🔁 Method: AWS X-Ray → OpenTelemetry Collector → Tempo (Grafana Cloud)

#### 🛠️ Step 1: Deploy OpenTelemetry Collector

```yaml
    receivers:
      awsxray:
        endpoint: 0.0.0.0:2000
    exporters:
      otlp:
        endpoint: tempo-us-central1.grafana.net:4317
        headers:
          Authorization: "Bearer ${var.api_key}"
        tls:
          insecure: false
    service:
      pipelines:
        traces:
          receivers: [awsxray]
          exporters: [otlp]
    EOT
```

#### ✅ Step 2: Enable Tracing in Lambda

```python
from aws_xray_sdk.core import xray_recorder, patch_all
patch_all()
```

#### 🔐 Step 3: IAM Permissions

The Lambda execution role includes `AWSXRayDaemonWriteAccess` so it can send trace data.

---

## 📈 Querying CloudWatch Metrics in Grafana Cloud

### 🧰 Method: Add CloudWatch as a Data Source

1. Open **Grafana Cloud UI**
2. Go to **Configuration → Data Sources → Add data source**
3. Choose **CloudWatch**
4. Configure using:
   - IAM Access Keys, or
   - IAM Role via AssumeRole (recommended)

### 🧪 Example Queries

#### Lambda Errors
```
Namespace: AWS/Lambda
Metric: Errors
Dimensions: FunctionName=api_funct
Statistic: Sum
```

#### API Gateway Latency
```
Namespace: AWS/ApiGateway
Metric: Latency
Dimensions: ApiName=observability-api, Stage=prod
```

---

## 🔗 Correlating Logs, Traces, and Metrics

### 🔄 Loki + Tempo Integration

To correlate traces with logs:

```python
logger.info(f"TraceID: {context.aws_request_id}")
```

In Grafana:
- Go to **Loki Data Source → Derived Fields**
- Map `trace_id` field to Tempo links

### 🔔 Alerts
- I configure **CloudWatch Alarms** and forward to Grafana
- Or use **Grafana Alerting** for integrated observability

---

## 🧭 Example Dashboards

### 🔹 API Performance
- Metrics: Lambda Duration, DynamoDB Latency (from CloudWatch)
- Logs: Recent errors (Loki)
- Traces: Long-running requests (Tempo)

### 🔸 Error Analysis
- Logs: `level = ERROR` filter (Loki)
- Traces: Error traces (Tempo)

### 🔸 DynamoDB Dashboard
- Metric: `ConsumedReadCapacityUnits` from AWS/DynamoDB

---

## 🛠️ Terraform Integration Tips

### 📦 Lambda Environment Variables

```hcl
  environment {
    variables = {
      DYNAMODB_TABLE          = var.dynamodb_table_name
      POWERTOOLS_SERVICE_NAME = "api_funct"
      LOKI_ENDPOINT           = var.loki_endpoint
      LOKI_API_KEY            = var.api_key
      AWS_XRAY_DAEMON_ADDRESS = var.xray_daemon_address
    }
  }

```



