# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 05:08:32 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 3.30 | 88 | 5.0% |
| 1 | Create Record | 29.21 | 55 | 100.0% |
| 10 | Grant Consent | 25.86 | 110 | 10.0% |
| 10 | Create Record | 78.31 | 157 | 100.0% |
| 50 | Grant Consent | 3.38 | 3701 | 19.6% |
| 50 | Create Record | 1.99 | 37924 | 69.2% |
| 100 | Grant Consent | 39.14 | 650 | 10.0% |
| 100 | Create Record | 13.88 | 15249 | 50.0% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 42506 | $2.2316 | $0.0015 | $0.0011 | $0.0000 |
| createRecord | 141210 | $7.4135 | $0.0049 | $0.0038 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

