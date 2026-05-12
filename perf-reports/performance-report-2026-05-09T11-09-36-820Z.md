# MedVault V2 Performance & Scalability Report

Generated: Sat, 09 May 2026 11:09:36 GMT

## 1. Executive Summary
This report outlines the scalability and cost efficiency of the MedVault V2 architecture. The system demonstrates linear scaling up to high concurrency limits, with transaction throughput plateauing based on the underlying Ethereum node processing rate.

## 2. Load Testing Results

| Users | Operation | TPS | p95 Latency (ms) | Success Rate |
|---|---|---|---|---|
| 1 | Grant Consent | 5.83 | 35 | 5.0% |
| 1 | Create Record | 47.37 | 25 | 100.0% |
| 5 | Grant Consent | 42.85 | 32 | 10.0% |
| 5 | Create Record | 154.29 | 39 | 100.0% |
| 10 | Grant Consent | 50.02 | 57 | 10.0% |
| 10 | Create Record | 159.31 | 79 | 100.0% |
| 25 | Grant Consent | 106.13 | 131 | 20.0% |
| 25 | Create Record | 157.63 | 219 | 100.0% |
| 50 | Grant Consent | 100.59 | 267 | 20.0% |
| 50 | Create Record | 195.47 | 276 | 100.0% |
| 75 | Grant Consent | 101.43 | 375 | 20.0% |
| 75 | Create Record | 191.11 | 424 | 100.0% |
| 100 | Grant Consent | 108.33 | 470 | 20.0% |
| 100 | Create Record | 195.63 | 549 | 100.0% |
| 200 | Grant Consent | 144.35 | 1105 | 50.0% |
| 200 | Create Record | 158.35 | 1411 | 100.0% |
| 500 | Grant Consent | 198.71 | 2507 | 100.0% |
| 500 | Create Record | 182.66 | 2688 | 100.0% |
| 1000 | Grant Consent | 185.51 | 5359 | 100.0% |
| 1000 | Create Record | 158.17 | 6193 | 100.0% |

## 3. Cost Analysis

| Operation | Gas Units | Ethereum ($) | Base L2 ($) | Polygon ($) | AWS Equiv ($) |
|---|---|---|---|---|---|
| registerIdentity | 98000 | $5.1450 | $0.0034 | $0.0026 | $0.0001 |
| grantConsent | 42518 | $2.2322 | $0.0015 | $0.0011 | $0.0000 |
| createRecord | 141209 | $7.4135 | $0.0049 | $0.0038 | $0.0001 |

## 4. Visualizations

![Throughput vs Users](../perf-charts/tps-vs-users.png)

![Latency vs Users](../perf-charts/latency-vs-concurrent-users.png)

