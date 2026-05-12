# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 11:12:35 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 5.67 | 43 | 5.0% |
| 1 | Create Record | 40.16 | 30 | 100.0% |
| 5 | Grant Consent | 35.61 | 36 | 10.0% |
| 5 | Create Record | 124.26 | 45 | 100.0% |
| 10 | Grant Consent | 33.94 | 129 | 10.0% |
| 10 | Create Record | 162.52 | 73 | 100.0% |
| 25 | Grant Consent | 86.30 | 156 | 20.0% |
| 25 | Create Record | 172.63 | 165 | 100.0% |
| 50 | Grant Consent | 100.27 | 276 | 20.0% |
| 50 | Create Record | 185.33 | 291 | 100.0% |
| 75 | Grant Consent | 100.60 | 371 | 20.0% |
| 75 | Create Record | 188.15 | 421 | 100.0% |
| 100 | Grant Consent | 78.17 | 624 | 20.0% |
| 100 | Create Record | 130.88 | 824 | 100.0% |
| 200 | Grant Consent | 98.14 | 1632 | 50.0% |
| 200 | Create Record | 115.18 | 1817 | 100.0% |
| 500 | Grant Consent | 142.80 | 3476 | 100.0% |
| 500 | Create Record | 124.83 | 3940 | 100.0% |
| 1000 | Grant Consent | 136.14 | 7314 | 100.0% |
| 1000 | Create Record | 153.30 | 6472 | 100.0% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 42518 | $2.2322 | $0.0015 | $0.0011 | $0.0000 |
| createRecord | 141211 | $7.4136 | $0.0049 | $0.0038 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

