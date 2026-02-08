---
name: Performance Testing
description: Execute load testing, stress testing, and performance bottleneck analysis
---

# Performance Testing

## Description

Plan and execute performance tests to validate system capacity, identify bottlenecks, and ensure the application meets non-functional requirements. This skill covers load testing, stress testing, spike testing, and performance report generation using k6 and Artillery.

## Users

This skill belongs exclusively to `agents/qa/qa-engineer.md`

## Core Knowledge

### Performance Test Types

| Type | Purpose | Pattern |
|------|---------|---------|
| Load test | Validate expected traffic | Ramp to target users, sustain, ramp down |
| Stress test | Find breaking point | Gradually increase beyond expected load |
| Spike test | Test sudden traffic surge | Instant jump to high load, then drop |
| Soak test | Find memory leaks | Moderate load for extended duration (hours) |

### k6 Load Test Script

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp up to 50 users
    { duration: '5m', target: 50 },   // Stay at 50 for 5 min
    { duration: '2m', target: 100 },  // Ramp up to 100
    { duration: '5m', target: 100 },  // Stay at 100 for 5 min
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],    // Less than 1% failure rate
  },
};

export default function () {
  const res = http.get('http://localhost:5000/api/v1/users');

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
    'response has data': (r) => JSON.parse(r.body).length > 0,
  });

  sleep(1);
}
```

### Performance Thresholds

Define these thresholds for every performance test:

| Metric | Target | Critical |
|--------|--------|----------|
| Response time (p50) | < 200ms | < 500ms |
| Response time (p95) | < 500ms | < 1000ms |
| Response time (p99) | < 1000ms | < 2000ms |
| Error rate | < 0.1% | < 1% |
| Throughput | per API contract | 80% of target |

### Bottleneck Analysis

When performance targets are not met, investigate in this order:

1. **Database queries**: Check for slow queries, missing indexes, N+1 patterns
2. **Network**: Check for excessive round trips, large payloads, missing compression
3. **Memory**: Check for memory leaks, excessive object allocation, missing disposal
4. **CPU**: Check for synchronous blocking, unoptimized algorithms, missing caching
5. **External services**: Check for slow third-party API calls, missing timeouts, missing circuit breakers

### Performance Report Template

```markdown
# Performance Test Report

## Test Configuration
- **Test type**: {Load | Stress | Spike | Soak}
- **Target system**: {URL}
- **Duration**: {total time}
- **Virtual users**: {max concurrent}
- **Date**: {ISO date}

## Results Summary
| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| p50 response time | < 200ms | {value} | PASS/FAIL |
| p95 response time | < 500ms | {value} | PASS/FAIL |
| Error rate | < 0.1% | {value} | PASS/FAIL |
| Total requests | - | {value} | - |
| Requests/second | - | {value} | - |

## Bottlenecks Identified
1. {description, root cause, recommendation}

## Recommendations
1. {actionable improvement}
```

## Quality Checkpoints

- [ ] Performance thresholds defined before test execution
- [ ] Test scripts simulate realistic user behavior (think time, varied endpoints)
- [ ] Test environment matches production configuration (or differences documented)
- [ ] Results include p50, p95, p99 latency metrics
- [ ] Report includes specific bottleneck analysis and recommendations
- [ ] Tests integrated into CI/CD pipeline for regression detection

## Example

### Input

"Run load test on the user API with 200 concurrent users"

### Output

k6 script targeting GET /api/v1/users, POST /api/v1/users, GET /api/v1/users/{id} with weighted distribution (60% GET list, 25% GET by ID, 15% POST). Ramp-up over 3 minutes to 200 VUs, sustain for 10 minutes, ramp-down over 2 minutes. Thresholds: p95 < 500ms, error rate < 1%. Performance report with results table and bottleneck analysis.
