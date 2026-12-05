# Performance & Load Testing

Load testing results for **The Roommies** backend API, executed against the production environment.

## Test Setup

| Parameter | Value |
|-----------|-------|
| **Tool** | [Grafana k6](https://k6.io/) |
| **Target** | `api.theroommies.gr` (production) |
| **Endpoint** | `/health` |
| **Infrastructure** | Railway Hobby plan, 1 replica, 384 MB RAM, EU West |
| **Duration** | 30 seconds per test |
| **Method** | Incremental VUs (virtual users) with 100ms think time |

## Results

| Test | VUs | Requests | Avg Response | p(95) | Throughput | Failed | Result |
|------|-----|----------|-------------|-------|------------|--------|--------|
| Baseline | 100 | 10,436 | 179 ms | 377 ms | 345 req/s | 0% | ✅ Stable |
| Peak | 350 | 32,517 | 204 ms | 421 ms | 1,068 req/s | 8.96% | ✅ Stable |

> **Failed %** represents HTTP 429 (Too Many Requests) from rate limiting. Expected behavior, not errors.

## Key Findings

- **Sub-250ms average** response times up to 350 concurrent users
- **Rate limiting** (Bucket4j, token-bucket) correctly enforces HTTP 429 under heavy load (8.96% at 350 VUs)
- **Peak throughput** of ~1,068 req/s at 350 VUs
- **Capacity headroom**: A shared-housing app realistically serves 5–20 concurrent users; the backend handles 350. A **17x–70x safety margin**

## Scalability Path

| Current | Planned |
|---------|---------|
| 1 replica, 384 MB RAM | Vertical scaling (more RAM/CPU) |
| In-memory rate limiting (Bucket4j) | Redis-backed Bucket4j for multi-replica consistency |
| Single instance | Horizontal scaling (multiple replicas behind load balancer) |

The architecture is **stateless** (no server-side sessions, JWT-based auth), making horizontal scaling a configuration change. No code modifications required.

> **Note:** Tests target the health endpoint. Authenticated endpoints involving database queries would show different throughput but follow the same scaling pattern.
