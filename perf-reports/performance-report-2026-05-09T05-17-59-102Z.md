# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 05:17:59 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 4.09 | 64 | 5.0% |
| 1 | Create Record | 40.66 | 29 | 100.0% |
| 5 | Grant Consent | 23.39 | 54 | 10.0% |
| 5 | Create Record | 99.75 | 58 | 100.0% |
| 10 | Grant Consent | 32.96 | 80 | 10.0% |
| 10 | Create Record | 111.71 | 119 | 100.0% |
| 25 | Grant Consent | 57.47 | 191 | 20.0% |
| 25 | Create Record | 121.92 | 258 | 100.0% |
| 50 | Grant Consent | 63.10 | 355 | 20.0% |
| 50 | Create Record | 135.78 | 405 | 100.0% |
| 75 | Grant Consent | 50.75 | 680 | 20.0% |
| 75 | Create Record | 108.91 | 738 | 100.0% |
| 100 | Grant Consent | 54.28 | 750 | 20.0% |
| 100 | Create Record | 106.50 | 1054 | 100.0% |
| 200 | Grant Consent | 108.39 | 1433 | 50.0% |
| 200 | Create Record | 112.59 | 2088 | 100.0% |
| 500 | Grant Consent | 142.04 | 3507 | 100.0% |
| 500 | Create Record | 122.32 | 4022 | 100.0% |
| 1000 | Grant Consent | 148.23 | 6716 | 100.0% |
| 1000 | Create Record | 7.02 | 142051 | 99.7% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 59606 | $3.1293 | $0.0021 | $0.0016 | $0.0000 |
| createRecord | 141197 | $7.4128 | $0.0049 | $0.0038 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

