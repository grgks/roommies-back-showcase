# Performance & Load Testing

Load testing results for **The Roommies** backend API, executed against the production environment.

## Test Setup

| Parameter | Value |
|-----------|-------|
| **Tool** | [Grafana k6](https://k6.io/) |
| **Target** | `api.theroommies.gr` (production) |
| **Endpoint** | `/api/health` |
| **Infrastructure** | Railway Hobby plan, 1 replica, 384 MB RAM, EU West |
| **Duration** | 30 seconds per test |
| **Method** | Incremental VUs (virtual users) with 100ms think time |

## Results

| Test | VUs | Requests | Avg Response | p(95) | Throughput | Result |
|------|-----|----------|-------------|-------|------------|--------|
| Warm-up | 20 | 2,759 | 112 ms | 130 ms | 91 req/s | ✅ Stable |
| Baseline | 100 | 13,390 | 116 ms | 130 ms | 444 req/s | ✅ Stable |
| Load | 200 | 25,588 | 126 ms | 155 ms | 847 req/s | ✅ Stable |
| Peak | 350 | 41,436 | 145 ms | 174 ms | 1,370 req/s | ✅ Stable |
| Stress | 400 | 28,016 | 268 ms | 410 ms | 926 req/s | ⚠️ Degradation onset |
| Overload | 500 | 27,675 | 378 ms | 777 ms | 907 req/s | ⚠️ Degradation |

## Key Findings

- **Linear scaling** from 20 to 350 concurrent users with sub-200ms response times
- **Zero errors** across all test runs (100% availability)
- **Peak throughput** of ~1,370 req/s at 350 VUs before connection queuing begins
- **Rate limiting** (Bucket4j, token-bucket) correctly returns HTTP 429 under excessive load
- **Capacity headroom**: A shared-housing app realistically serves 5–20 concurrent users; the backend handles 350. A **17x–70x safety margin**

## Scalability Path

| Current | Planned |
|---------|---------|
| 1 replica, 384 MB RAM | Vertical scaling (more RAM/CPU) |
| In-memory rate limiting (Bucket4j) | Redis-backed Bucket4j for multi-replica consistency |
| Single instance | Horizontal scaling (multiple replicas behind load balancer) |

The architecture is **stateless** (no server-side sessions, JWT-based auth), making horizontal scaling a configuration change. No code modifications required.

> **Note:** Tests target a lightweight health endpoint. Authenticated endpoints involving database queries would show lower throughput but follow the same scaling pattern.
