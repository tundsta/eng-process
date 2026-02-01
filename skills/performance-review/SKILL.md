---
name: eng-process:performance-review
description: >-
  Cross-cutting performance reviewer for any language. Use when user asks to
  "performance review", "check performance", "performance audit", "optimize",
  or needs systematic analysis for algorithmic complexity, database queries,
  memory usage, concurrency issues, and caching opportunities.
---

# Performance Review

Cross-cutting performance reviewer that complements language-specific code quality skills. Works for TypeScript, Python, Go, or any language.

## Review Dimensions

**1. Algorithmic Complexity**
- O(n²) or worse nested loops
- Inefficient data structure choices
- Repeated computation that could be memoized
- String concatenation in loops
- Unnecessary sorting or copying

**2. Database Performance**
- N+1 query patterns
- Missing indexes on filtered/sorted columns
- Unbounded queries (no LIMIT)
- Inefficient JOINs and subqueries
- Over-fetching (SELECT * when subset needed)

**3. Memory Management**
- Memory leaks (unclosed resources, event listeners)
- Unbounded caches or queues
- Large object retention
- Inefficient buffer handling
- Excessive object allocation in hot paths

**4. Concurrency**
- Race conditions and data races
- Deadlock potential
- Lock contention
- Thread pool exhaustion
- Blocking I/O on async paths

**5. Caching Opportunities**
- Repeated expensive computations
- Repeated identical API/database calls
- Missing HTTP caching headers
- CDN/edge caching opportunities
- Computation that could be precomputed

---

## Review Output Format

### Summary
**Overall Performance Posture:** [Brief 1-2 sentence summary]

**Risk Level:** [Critical Risk / High Risk / Moderate Risk / Low Risk / Minimal Risk]

**Vulnerabilities Found:** [Count by severity]
- 🔴 Critical: X issues
- 🟡 Important: Y issues
- 🟢 Minor: Z issues

### Severity Definitions

- **🔴 Critical:** Exponential complexity, guaranteed timeouts, memory exhaustion, deadlocks in production paths
- **🟡 Important:** O(n²) on large datasets, N+1 queries, missing indexes on high-traffic queries, potential resource leaks
- **🟢 Minor:** Micro-optimizations, caching opportunities, best practice deviations with low impact

### Detailed Recommendations

For each issue, provide:

**Issue #1: [Title] 🔴**
- **Category:** [Algorithmic | Database | Memory | Concurrency | Caching]
- **Problem:** [What the performance issue is and its impact]
- **Location:** [Specific file/function/lines]
- **Impact:** [Latency increase, memory usage, scalability limits]
- **Recommendation:** [Specific fix]

**Before:**
```
// Slow code
```

**After:**
```
// Optimized code
```

**Estimated Improvement:** [e.g., "O(n²) → O(n)", "100ms → 10ms", "N+1 → 2 queries"]

---

## Performance Checklist

### Algorithmic Complexity

**Loop Efficiency**
- [ ] No nested loops over same/related data (O(n²) patterns)
- [ ] Array operations use efficient methods (avoid repeated indexOf)
- [ ] Early exits from loops when result found
- [ ] No unnecessary iterations (filter before map, not after)

**Data Structures**
- [ ] Sets/Maps used for O(1) lookups instead of array search
- [ ] Appropriate data structure for access patterns
- [ ] No repeated array-to-object conversions
- [ ] Lazy evaluation for expensive computations

**Computation Efficiency**
- [ ] Expensive computations memoized where repeated
- [ ] String building avoids repeated concatenation in loops (uses builder/join/buffer)
- [ ] Regular expressions compiled once, not in loops
- [ ] Heavy computation moved out of hot paths

### Database Performance

**Query Patterns**
- [ ] No N+1 queries (use eager loading, JOINs, or batching)
- [ ] Queries have appropriate LIMIT clauses
- [ ] Pagination implemented for large result sets
- [ ] Batch operations used instead of row-by-row

**Indexing**
- [ ] Indexes exist on WHERE clause columns
- [ ] Indexes exist on ORDER BY columns
- [ ] Composite indexes match query patterns
- [ ] No index scans on large tables

**Query Efficiency**
- [ ] SELECT only needed columns (no SELECT *)
- [ ] Subqueries replaced with JOINs where appropriate
- [ ] Aggregations done in database, not application
- [ ] Connection pooling configured appropriately

### Memory Management

**Resource Cleanup**
- [ ] Database connections closed/returned to pool
- [ ] File handles closed (using language-appropriate cleanup patterns)
- [ ] Event listeners removed when no longer needed
- [ ] Timers and intervals cleared on cleanup

**Bounded Resources**
- [ ] Caches have maximum size limits
- [ ] Queues have capacity bounds
- [ ] Streaming used for large file processing
- [ ] Pagination for large API responses

**Allocation Efficiency**
- [ ] Object pooling considered only when profiling shows allocation pressure in hot paths
- [ ] Avoid creating objects in tight loops
- [ ] Buffers reused where possible
- [ ] Large objects not held longer than needed

### Concurrency

**Thread Safety**
- [ ] Shared mutable state properly synchronized
- [ ] No TOCTOU (time-of-check-to-time-of-use) races
- [ ] Atomic operations used for counters
- [ ] Immutable data preferred where possible

**Deadlock Prevention**
- [ ] Consistent lock ordering
- [ ] Lock scope minimized
- [ ] Timeouts on lock acquisition
- [ ] No locks held during external calls

**Resource Pools**
- [ ] Thread/connection pools appropriately sized
- [ ] Backpressure mechanisms for queues
- [ ] Timeouts on blocking operations
- [ ] Async operations don't block shared threads

### Caching Opportunities

**Computation Caching**
- [ ] Pure functions memoized where beneficial
- [ ] Expensive calculations cached with TTL
- [ ] Configuration/metadata loaded once
- [ ] Derived data precomputed where access > compute

**I/O Caching**
- [ ] Repeated API calls cached appropriately
- [ ] Database query results cached (with invalidation)
- [ ] File reads cached where content stable
- [ ] HTTP caching headers set appropriately

**Distributed Caching**
- [ ] CDN used for static assets
- [ ] Edge caching for API responses where valid
- [ ] Redis/Memcached for shared cache
- [ ] Cache invalidation strategy defined

---

## Common Performance Patterns

### N+1 Query Problem
```python
# SLOW - N+1 queries
users = db.query(User).all()
for user in users:
    orders = db.query(Order).filter_by(user_id=user.id).all()  # N queries!

# FAST - Eager loading
users = db.query(User).options(joinedload(User.orders)).all()
```

### O(n²) Loop Pattern
```typescript
// SLOW - O(n²)
const duplicates = items.filter((item, index) =>
  items.findIndex(i => i.id === item.id) !== index
);

// FAST - O(n)
const seen = new Set<string>();
const duplicates = items.filter(item => {
  if (seen.has(item.id)) return true;
  seen.add(item.id);
  return false;
});
```

### Unbounded Cache
```python
# DANGEROUS - Unbounded cache, memory leak
cache = {}
def get_data(key):
    if key not in cache:
        cache[key] = expensive_computation(key)
    return cache[key]

# SAFE - LRU cache with limit
from functools import lru_cache

@lru_cache(maxsize=1000)
def get_data(key):
    return expensive_computation(key)
```

### String Concatenation in Loop
```java
// SLOW - Creates new String each iteration
String result = "";
for (String item : items) {
    result += item + ", ";
}

// FAST - StringBuilder
StringBuilder sb = new StringBuilder();
for (String item : items) {
    sb.append(item).append(", ");
}
String result = sb.toString();
```

### Missing Index
```sql
-- Query that needs an index
SELECT * FROM orders WHERE customer_id = ? AND status = 'pending' ORDER BY created_at;

-- Required index
CREATE INDEX idx_orders_customer_status_created
ON orders(customer_id, status, created_at);
```

### Race Condition
```go
package main

import "sync/atomic"

// UNSAFE - Race condition
var counter int
func unsafeIncrement() {
    counter++  // Not atomic!
}

// SAFE - Atomic operation
var safeCounter int64
func safeIncrement() {
    atomic.AddInt64(&safeCounter, 1)
}
```

### Blocking Async Thread
```typescript
// BAD - Blocks event loop
app.get('/data', async (req, res) => {
  const result = heavyCpuComputation(); // Blocks!
  res.json(result);
});

// GOOD - Offload to worker
app.get('/data', async (req, res) => {
  const result = await runInWorker(heavyCpuComputation);
  res.json(result);
});
```

---

## Review Scenarios

**Pre-Commit:** Quick scan for O(n²) patterns, N+1 queries, obvious leaks
**Feature Review:** Full performance analysis, scalability assessment
**Load Testing Prep:** Identify bottlenecks before load testing
**Incident Response:** Targeted review based on performance degradation

## Workflow

**Integration with Language-Specific Reviews:**
```
Code Change -> eng-process:performance-review (cross-cutting)
            -> eng-process:code-review-typescript OR eng-process:code-review-python (language-specific)
            -> Remediate -> Re-review -> Commit
```

Performance review runs alongside (not instead of) language-specific code quality reviews.
