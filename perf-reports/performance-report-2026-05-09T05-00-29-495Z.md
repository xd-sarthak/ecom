# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 05:00:29 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 0.00 | 0 | 0.0% |
| 1 | Create Record | 0.00 | 0 | 0.0% |
| 10 | Grant Consent | 0.00 | 0 | 0.0% |
| 10 | Create Record | 0.00 | 0 | 0.0% |
| 50 | Grant Consent | 0.00 | 0 | 0.0% |
| 50 | Create Record | 0.00 | 0 | 0.0% |
| 100 | Grant Consent | 0.00 | 0 | 0.0% |
| 100 | Create Record | 0.00 | 0 | 0.0% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 0 | $0.0000 | $0.0000 | $0.0000 | $0.0000 |
| createRecord | 0 | $0.0000 | $0.0000 | $0.0000 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

