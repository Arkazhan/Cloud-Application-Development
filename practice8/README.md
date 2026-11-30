# Practice 8 — Observability, Operations and Cost Management

## 1. Custom Metric

Created a custom CloudWatch metric named `OrdersPlaced` in the `CourseProject/Orders` namespace.

## 2. CloudWatch Logs Insights

Created the `Practice8-Logs` log group with structured JSON test logs.

Used Logs Insights to find errors by type and route.

Query: `error-query.txt`

## 3. CloudWatch Alarm

Created `Practice8-ErrorAlarm` using the custom `ErrorCount` metric.

Configured SNS email notifications and successfully tested the alarm by generating an error event.

The alarm changed to the `ALARM` state.

## 4. CloudWatch Dashboard

Created `Practice8-Dashboard` with five widgets:

- RequestCount
- ErrorCount
- ResponseLatency
- CPUUsage
- Alarm status

Dashboard configuration: `dashboard.json`

Traffic, latency and CPU metrics use demonstration data.

## 5. AWS X-Ray Tracing

Created `Practice8-Tracing` Lambda and connected it to `Practice8-API` using REST API Gateway.

Enabled active tracing and verified the trace map with three nodes:

- API Gateway
- Lambda Context
- Lambda Function

## 6. AWS Budget

Created `Practice8-Monthly-Budget` with a monthly limit of $5.

Configured notifications at 50% and 100% of actual costs.

## Conclusion

Configured AWS monitoring, logging, alerting, dashboards, tracing and cost notifications.

Successfully tested the alarm and distributed tracing. Temporary AWS resources will be removed after collecting evidence.
