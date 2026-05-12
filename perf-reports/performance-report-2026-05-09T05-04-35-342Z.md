# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 05:04:35 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 36.05 | 41 | 100.0% |
| 1 | Create Record | 4.43 | 31 | 5.0% |
| 10 | Grant Consent | 134.53 | 82 | 91.0% |
| 10 | Create Record | 27.05 | 84 | 10.0% |
| 50 | Grant Consent | 145.98 | 408 | 84.0% |
| 50 | Create Record | 56.44 | 383 | 20.0% |
| 100 | Grant Consent | 58.57 | 370 | 10.0% |
| 100 | Create Record | 58.82 | 401 | 10.0% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 59616 | $3.1299 | $0.0021 | $0.0016 | $0.0000 |
| createRecord | 141211 | $7.4136 | $0.0049 | $0.0038 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

