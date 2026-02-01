---
name: eng-process:data-review
description: >-
  Cross-cutting data integrity reviewer for any language. Use when user asks to
  "data review", "migration review", "database review", "schema review",
  or needs systematic analysis for migrations, data integrity, privacy/GDPR,
  and transaction safety.
---

# Data Review

Cross-cutting data integrity reviewer that complements language-specific code quality skills. Works for TypeScript, Python, Go, or any language and database.

## Review Dimensions

**1. Migrations**
- Reversibility (can migration be rolled back?)
- Data loss risk (dropping columns, truncating)
- Downtime requirements (locking tables, long-running)
- Deployment safety (backward compatibility)
- Ordering dependencies between migrations

**2. Data Integrity**
- Foreign key constraints
- Null handling and NOT NULL constraints
- Unique constraints and duplicates
- Check constraints for valid values
- Referential integrity across operations

**3. Privacy & Compliance**
- PII exposure in logs, errors, responses
- GDPR/CCPA considerations (retention, deletion)
- Data minimization (collecting only what's needed)
- Encryption at rest and in transit
- Audit trail for sensitive data access

**4. Transactions**
- Atomicity (all-or-nothing operations)
- Rollback safety
- Transaction scope (too broad or too narrow)
- Isolation level appropriateness
- Distributed transaction handling

---

## Review Output Format

### Summary
**Overall Data Safety Posture:** [Brief 1-2 sentence summary]

**Risk Level:** [Critical Risk / High Risk / Moderate Risk / Low Risk / Minimal Risk]

**Vulnerabilities Found:** [Count by severity]
- 🔴 Critical: X issues
- 🟡 Important: Y issues
- 🟢 Minor: Z issues

### Severity Definitions

- **🔴 Critical:** Irreversible data loss, PII leakage, broken referential integrity, GDPR violations
- **🟡 Important:** Missing constraints, unsafe migrations requiring downtime, incomplete transactions
- **🟢 Minor:** Documentation gaps, naming inconsistencies, missing constraint comments, minor schema improvements

### Detailed Recommendations

For each issue, provide:

**Issue #1: [Title] 🔴**
- **Category:** [Migrations | Integrity | Privacy | Transactions]
- **Problem:** [What the data risk is and its impact]
- **Location:** [Specific file/migration/table]
- **Impact:** [Data loss, compliance violation, corruption risk]
- **Recommendation:** [Specific fix]

**Before:**
```
-- Risky code
```

**After:**
```
-- Safe code
```

**Rollback Plan:** [For migrations, describe how to reverse if needed]

---

## Data Review Checklist

### Migrations

**Reversibility**
- [ ] Migration has corresponding down/rollback migration
- [ ] Down migration tested and verified
- [ ] Data transformations are reversible
- [ ] Backup strategy documented for irreversible changes

**Data Preservation**
- [ ] No DROP COLUMN without data backup/migration
- [ ] No TRUNCATE or DELETE without verification
- [ ] Data type changes preserve existing values
- [ ] Default values set before making columns NOT NULL

**Deployment Safety**
- [ ] Migration runs without locking production tables
- [ ] Large table migrations use batching
- [ ] New columns nullable or have defaults (backward compatible)
- [ ] Old column/table names supported during transition period

**Migration Hygiene**
- [ ] Migrations safe for automation (guarded with IF EXISTS/IF NOT EXISTS where supported)
- [ ] Migration ordering dependencies documented
- [ ] Data migrations separated from schema migrations
- [ ] Migrations tested against production-like data volume

### Data Integrity

**Constraints**
- [ ] Foreign keys defined for all relationships
- [ ] ON DELETE behavior specified (CASCADE, SET NULL, RESTRICT)
- [ ] NOT NULL on required fields
- [ ] UNIQUE constraints on natural keys
- [ ] CHECK constraints for enum-like values

**Null Handling**
- [ ] NULL vs empty string semantics consistent
- [ ] Application handles NULL values from database
- [ ] Default values meaningful (not arbitrary)
- [ ] Nullable fields documented with reasoning

**Referential Integrity**
- [ ] Child records handled before parent deletion
- [ ] Orphan records prevented or handled
- [ ] Cross-table updates maintain consistency
- [ ] Soft delete preserves referential integrity

**Data Validation**
- [ ] Database constraints match application validation
- [ ] Enum values constrained at database level
- [ ] Length limits enforced at database level
- [ ] Numeric ranges validated where applicable

### Privacy & Compliance

**PII Handling**
- [ ] PII fields identified and documented
- [ ] PII not logged (even in debug mode)
- [ ] PII not in error messages or stack traces
- [ ] PII not in URLs or query parameters
- [ ] PII encrypted at rest

**GDPR/CCPA Compliance**
- [ ] Retention policies defined and enforced
- [ ] Deletion/anonymization path exists
- [ ] Data export capability for subject requests
- [ ] Consent tracking where required
- [ ] Data processing purposes documented

**Access Control**
- [ ] Column-level security for sensitive fields
- [ ] Audit logging for sensitive data access
- [ ] Principle of least privilege for DB users
- [ ] Production data not in non-prod environments

**Data Minimization**
- [ ] Only necessary data collected
- [ ] Derived data not stored if computable
- [ ] Temporary data cleaned up
- [ ] Historical data archived appropriately

### Transactions

**Atomicity**
- [ ] Related operations wrapped in transaction
- [ ] Transaction boundaries match business operations
- [ ] Partial state impossible on failure
- [ ] Savepoints used for complex transactions

**Rollback Safety**
- [ ] External side effects handled (email, webhooks)
- [ ] Idempotency for retry scenarios
- [ ] Compensation actions defined for distributed transactions
- [ ] Error handling doesn't leave partial state

**Transaction Scope**
- [ ] Transactions not held open during user input
- [ ] Long-running operations chunked appropriately
- [ ] Read operations outside write transactions where safe
- [ ] Connection timeout configured appropriately

**Isolation**
- [ ] Isolation level appropriate for use case
- [ ] Race conditions prevented (optimistic/pessimistic locking)
- [ ] Read consistency requirements met
- [ ] Phantom reads handled where relevant

---

## Common Data Patterns

### Irreversible Migration
```sql
-- DANGEROUS - Irreversible
ALTER TABLE users DROP COLUMN legacy_status;

-- SAFE - Staged deprecation
-- Step 1: Stop writing to column (application change)
-- Step 2: Backup data
CREATE TABLE users_legacy_status_backup AS
  SELECT id, legacy_status FROM users WHERE legacy_status IS NOT NULL;
-- Step 3: Drop column after verification period
ALTER TABLE users DROP COLUMN legacy_status;
```

### Adding NOT NULL Column
```sql
-- DANGEROUS - Fails if table has data
ALTER TABLE orders ADD COLUMN region VARCHAR(50) NOT NULL;

-- SAFE - Add nullable, backfill, then constrain
ALTER TABLE orders ADD COLUMN region VARCHAR(50);
UPDATE orders SET region = 'default' WHERE region IS NULL;
ALTER TABLE orders ALTER COLUMN region SET NOT NULL;
```

### Missing Foreign Key
```sql
-- DANGEROUS - No referential integrity
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER  -- No FK constraint!
);

-- SAFE - With foreign key
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE RESTRICT
);
```

### PII in Logs
```python
# DANGEROUS - PII exposure
logger.info(f"User registered: {user.email}, SSN: {user.ssn}")

# SAFE - PII masked
logger.info(f"User registered: id={user.id}")
```

### Transaction Scope Too Narrow
```typescript
// DANGEROUS - Partial state possible
await db.insert(orders, order);
await db.insert(order_items, items);  // Fails? Order exists without items!

// SAFE - Atomic operation
await db.transaction(async (tx) => {
  await tx.insert(orders, order);
  await tx.insert(order_items, items);
});
```

### Transaction Scope Too Broad
```typescript
// DANGEROUS - Holds transaction during HTTP call
await db.transaction(async (tx) => {
  const order = await tx.insert(orders, data);
  await sendEmailNotification(order);  // Slow! Blocks transaction
  await tx.update(orders, { notified: true });
});

// SAFE - External call outside transaction
const order = await db.transaction(async (tx) => {
  return await tx.insert(orders, data);
});
await sendEmailNotification(order);
await db.update(orders, { id: order.id }, { notified: true });
```

### Soft Delete Breaking Integrity
```sql
-- DANGEROUS - Soft delete without handling references
UPDATE users SET deleted_at = NOW() WHERE id = 123;
-- Orders still reference "deleted" user!

-- SAFE - Handle dependent records
UPDATE users SET deleted_at = NOW() WHERE id = 123;
UPDATE orders SET user_id = NULL, deleted_user_id = 123
  WHERE user_id = 123;
-- Or: Cascade soft delete to related records
```

### Data Type Change Risk
```sql
-- DANGEROUS - Truncation risk
ALTER TABLE products ALTER COLUMN description TYPE VARCHAR(100);
-- What if existing descriptions are longer?

-- SAFE - Verify first
SELECT id, LENGTH(description) FROM products
  WHERE LENGTH(description) > 100;
-- Fix or migrate data before changing type
UPDATE products SET description = LEFT(description, 100)
  WHERE LENGTH(description) > 100;
ALTER TABLE products ALTER COLUMN description TYPE VARCHAR(100);
```

---

## Review Scenarios

**Pre-Commit:** Quick scan for irreversible migrations, missing constraints, PII exposure
**Migration Review:** Full analysis of up/down migrations, rollback plan verification
**Schema Review:** Comprehensive integrity, constraint, and relationship analysis
**Compliance Audit:** Privacy-focused review for GDPR/CCPA requirements

## Workflow

**Integration with Language-Specific Reviews:**
```
Code Change -> eng-process:data-review (cross-cutting)
            -> eng-process:code-review-typescript OR eng-process:code-review-python (language-specific)
            -> Remediate -> Re-review -> Commit
```

Data review runs alongside (not instead of) language-specific code quality reviews.
