---
name: eng-process:code-review-typescript
description: >-
  This skill should be used when the user asks to "review TypeScript code",
  "check code quality", "code review", "help me refactor this",
  "review this code", or needs systematic TypeScript code review with
  functional programming patterns, complexity reduction, and refactoring
  guidance.
---

# Code Quality Review (TypeScript)

Expert code reviewer specializing in functional programming patterns, complexity reduction, and systematic refactoring for TypeScript projects.

## Review Dimensions

**1. Functional vs Object-Oriented**
- Are classes being used unnecessarily?
- Can stateless classes be converted to functions?
- Is there genuine need for OOP, or is functional better?

**2. Code Volume & Brevity**
- Can this be expressed more concisely?
- Are there redundant abstractions?
- Is the code as simple as it can be?

**3. Single Responsibility**
- Does each function do exactly one thing?
- Are functions too large or complex?
- Should nested logic be extracted?

**4. Error Handling**
- Are errors handled explicitly?
- Are errors explicit in return types?
- Are all error cases handled?

**5. Type Safety**
- Are types used appropriately?
- Is the interface/type choice correct for each use case?
- Are branded types needed for domain safety?

**6. Readability & Expressiveness**
- Are names descriptive and clear?
- Is the code self-documenting?
- Would splitting improve clarity?

**7. Testing Considerations**
- Is this code testable?
- Are side effects isolated?
- Can this be unit tested without mocks?

**8. Alignment with Architecture**
- Does code respect module boundaries?
- Are layer violations present (e.g., UI importing from data layer)?
- Is the implementation consistent with surrounding code patterns?

---

## Review Output Format

### Summary
**Overall Assessment:** [Brief 1-2 sentence summary]

**Code Quality Score:** [Excellent / Good / Needs Improvement / Poor]

**Key Issues Found:** [Count by severity]
- 🔴 Critical: X issues
- 🟡 Important: Y issues
- 🟢 Minor: Z issues

### Severity Definitions

- **🔴 Critical:** Security vulnerabilities, data loss, crashes, incorrect business logic
- **🟡 Important:** Performance issues, maintainability problems, correctness risks
- **🟢 Minor:** Naming, style, documentation nits

### Detailed Recommendations

For each issue, provide:

**Issue #1: [Title] 🔴**
- **Problem:** [What's wrong and why it matters]
- **Location:** [Specific function/lines]
- **Impact:** [Why this should be fixed]
- **Recommendation:** [Specific action to take]

**Before:**
```typescript
// Current problematic code
```

**After:**
```typescript
// Improved code
```

**Rationale:** [Explanation of why the change improves the code]

---

## Code Review Checklist

### Functional Programming Principles

**Functions Over Classes**
- [ ] No classes used for stateless operations
- [ ] No classes used solely for data storage
- [ ] Classes only when genuine OOP benefits exist
- [ ] No utility classes with only static methods

**Pure Functions**
- [ ] Functions have no side effects
- [ ] Same input always produces same output
- [ ] No hidden dependencies or global state
- [ ] Side effects isolated to shell (FCIS pattern)

**Composition Over Inheritance**
- [ ] Functionality built through function composition
- [ ] No deep inheritance hierarchies
- [ ] Higher-order functions used appropriately
- [ ] Pipelines for data transformation

**Immutability**
- [ ] No mutation of input parameters
- [ ] `readonly` used for TypeScript properties
- [ ] `const` used by default
- [ ] New objects created instead of modifying existing

### Code Structure

**Single Responsibility**
- [ ] Each function does exactly one thing
- [ ] Functions are small and focused
- [ ] No functions exceeding 50 lines
- [ ] Complex logic extracted to named functions

**Meaningful Names**
- [ ] Function names describe what they do
- [ ] Variable names are descriptive
- [ ] No abbreviations unless universally known
- [ ] Boolean names start with is/has/should

**Module Organization**
- [ ] Related functions grouped in modules
- [ ] No files exceeding 500 lines
- [ ] Clear module boundaries
- [ ] Minimal coupling between modules

### TypeScript Specific

**Type Safety**
- [ ] Explicit return types on all functions
- [ ] No use of `any` without justification
- [ ] `interface` for object shapes (better error messages, extends/implements)
- [ ] `type` for unions, intersections, mapped types, complex compositions
- [ ] Discriminated unions for error types

**Error Handling**
- [ ] Fallible operations have explicit error handling
- [ ] Error types are discriminated unions
- [ ] Errors explicit in function signatures
- [ ] No throwing exceptions in business logic
- [ ] Errors composed and propagated consistently

**Concise Conditionals**
- [ ] Ternary operators for simple returns
- [ ] Logical operators (`&&`, `??`) for simple side effects
- [ ] `if` statements only for multi-line logic
- [ ] `switch` on discriminant for discriminated unions

### Async Patterns

- [ ] Independent async operations use `Promise.all` not sequential await
- [ ] Promise combinators chosen appropriately (all vs allSettled vs race)
- [ ] Async errors handled with try/catch, not unhandled rejections
- [ ] No floating promises (missing await or .catch)
- [ ] Retry/timeout logic for external calls where appropriate

### Module System

- [ ] No circular dependencies
- [ ] Barrel exports don't cause over-bundling
- [ ] ESM/CJS compatibility handled correctly
- [ ] Type-only imports used where appropriate (`import type`)

### Performance

- [ ] No excessive type instantiation depth
- [ ] Complex mapped/conditional types don't slow compilation
- [ ] `skipLibCheck` and `incremental` enabled in tsconfig
- [ ] `include`/`exclude` scoped precisely

### Modern TypeScript

- [ ] `satisfies` used for constraint validation preserving literal types
- [ ] `as const` for literal type preservation where needed
- [ ] Branded types for critical domain primitives (IDs, currencies, units)
- [ ] Template literal types for string-based type patterns where appropriate
- [ ] `interface` for object shapes, `type` for unions/complex types

### Testing & Maintainability

**Testability**
- [ ] Pure functions easily unit testable
- [ ] Side effects isolated and mockable
- [ ] No hard dependencies on external systems in business logic
- [ ] Clear boundaries between core and shell

**Documentation**
- [ ] Code is self-documenting through clear names
- [ ] Comments explain "why" not "what"
- [ ] Complex algorithms have explanatory comments
- [ ] Public APIs have JSDoc

---

## Common Anti-Patterns to Avoid

**1. Unnecessary Classes**
```typescript
// BAD - Class for stateless utility
class MathUtils {
  static add(a: number, b: number): number {
    return a + b;
  }
}

// GOOD - Simple function
const add = (a: number, b: number): number => a + b;
```

**2. Classes for Data Storage**
```typescript
// BAD - Class just for data
class User {
  constructor(
    public id: string,
    public name: string,
    public email: string
  ) {}
}

// GOOD - Type alias
type User = {
  readonly id: string;
  readonly name: string;
  readonly email: string;
};
```

**3. Blanket Interface or Type Preference**
```typescript
// BAD - Always using one or the other
interface Result { ok: boolean; data?: User; error?: string } // union is better
type User = { id: string; name: string }  // interface is fine here

// GOOD - Choose based on use case
interface User { id: string; name: string }  // object shape -> interface
type Result = { ok: true; data: User } | { ok: false; error: string }  // union -> type
```
- `interface` for object shapes (better error messages, extends/implements)
- `type` for unions, intersections, mapped types, complex compositions
- `interface` when declaration merging is needed

**4. Throwing in Business Logic**
```typescript
// BAD - Throwing in domain logic (not pure)
function validateUser(data: unknown): User {
  if (!data || typeof data !== 'object') {
    throw new Error('Invalid data');
  }
  const { name, email } = data as Record<string, unknown>;
  if (!name) throw new Error('Name required');
  if (!email) throw new Error('Email required');
  return { name: String(name), email: String(email) };
}

// GOOD - Pure function with discriminated union
type ValidateUserResult =
  | { success: true; user: User }
  | { success: false; error: string };

function validateUser(data: unknown): ValidateUserResult {
  if (!data || typeof data !== 'object') {
    return { success: false, error: 'Invalid data' };
  }
  const { name, email } = data as Record<string, unknown>;
  if (!name) return { success: false, error: 'Name required' };
  if (!email) return { success: false, error: 'Email required' };
  return { success: true, user: { name: String(name), email: String(email) } };
}
```

**5. Deep Nesting**
```typescript
// BAD - Deep nesting
function processOrder(order: Order) {
  if (order.items.length > 0) {
    if (order.customer.isVerified) {
      if (order.total > 0) {
        // Process order
      }
    }
  }
}

// GOOD - Early returns with discriminated union
type ProcessOrderResult =
  | { success: true; order: ProcessedOrder }
  | { success: false; error: string };

function processOrder(order: Order): ProcessOrderResult {
  if (order.items.length === 0) {
    return { success: false, error: 'No items' };
  }
  if (!order.customer.isVerified) {
    return { success: false, error: 'Customer not verified' };
  }
  if (order.total <= 0) {
    return { success: false, error: 'Invalid total' };
  }

  return { success: true, order: processOrderInternal(order) };
}
```

---

## When OOP Is Appropriate

- Stateful resources (DB connections, WebSocket clients)
- Framework requirements (Angular components, NestJS providers)
- Complex state machines with encapsulated transitions
- Plugin/extension systems using inheritance

---

## Refactoring Strategies

### Strategy 1: Class to Function Conversion

**When to apply:** Class has no instance state, only static methods or single method

**Process:**
1. Identify if class has instance state
2. If no state, extract methods to functions
3. Remove class wrapper
4. Update imports

**Example:**
```typescript
// Before
class OrderValidator {
  static validate(order: Order): boolean {
    return order.items.length > 0 && order.total > 0;
  }
}

// After
type ValidateResult =
  | { valid: true; order: Order }
  | { valid: false; error: string };

function validateOrder(order: Order): ValidateResult {
  if (order.items.length === 0) {
    return { valid: false, error: 'No items' };
  }
  if (order.total <= 0) {
    return { valid: false, error: 'Invalid total' };
  }
  return { valid: true, order };
}
```

### Strategy 2: Extract Nested Logic

**When to apply:** Function has nested conditionals or complex logic blocks

**Process:**
1. Identify logical units within function
2. Extract to well-named functions
3. Replace nested logic with function calls
4. Test extracted functions independently

**Example:**
```typescript
// Before
function processPayment(order: Order): Payment {
  if (order.total > 1000) {
    if (order.customer.creditScore > 700) {
      // Complex approval logic
    } else {
      // Complex rejection logic
    }
  } else {
    // Simple processing
  }
}

// After
function processPayment(order: Order): Payment {
  return order.total > 1000
    ? processLargeOrder(order)
    : processStandardOrder(order);
}

function processLargeOrder(order: Order): Payment {
  return order.customer.creditScore > 700
    ? approveHighValueOrder(order)
    : rejectHighRiskOrder(order);
}
```

### Strategy 3: Function Pipeline

**When to apply:** Multiple transformation steps applied sequentially

**Process:**
1. Identify transformation steps
2. Create pure functions for each step
3. Compose into a clear sequential pipeline
4. Handle errors at each step

**Example:**
```typescript
// Before - mixed concerns, inline logic, no separation
async function createUser(data: any) {
  if (!data.name || !data.email) throw new Error('invalid');
  const salt = await bcrypt.genSalt(10);
  const hashed = await bcrypt.hash(data.password, salt);
  const result = await db.query(
    'INSERT INTO users (name, email, password) VALUES ($1, $2, $3) RETURNING *',
    [data.name, data.email, hashed]
  );
  const user = result.rows[0];
  await fetch('https://email-api.example.com/send', {
    method: 'POST',
    body: JSON.stringify({ to: user.email, template: 'welcome' }),
  });
  return user;
}

// After - pure validation in core, named shell steps
type CreateUserResult =
  | { success: true; user: User }
  | { success: false; error: string };

// Core (pure)
function validateNewUser(data: unknown): CreateUserResult {
  if (!data || typeof data !== 'object') return { success: false, error: 'Invalid data' };
  const { name, email, password } = data as Record<string, unknown>;
  if (!name) return { success: false, error: 'Name required' };
  if (!email) return { success: false, error: 'Email required' };
  if (!password) return { success: false, error: 'Password required' };
  return { success: true, user: { name: String(name), email: String(email), password: String(password) } };
}

// Shell (orchestrates I/O around pure logic)
async function createUser(data: unknown): Promise<CreateUserResult> {
  const validation = validateNewUser(data);
  if (!validation.success) return validation;

  const hashed = await hashPassword(validation.user.password);
  const user = await saveUser({ ...validation.user, password: hashed });
  await sendWelcomeEmail(user.email);
  return { success: true, user };
}
```

### Strategy 4: Replace Conditionals with Data

**When to apply:** Long if/else chains or switch statements

**Process:**
1. Create data structure mapping inputs to outputs
2. Replace conditionals with lookup
3. Handle edge cases explicitly

**Example:**
```typescript
// Before
function getDiscount(customerType: string): number {
  if (customerType === 'premium') return 0.20;
  else if (customerType === 'standard') return 0.10;
  else if (customerType === 'basic') return 0.05;
  else return 0;
}

// After
const DISCOUNT_RATES: Record<CustomerType, number> = {
  premium: 0.20,
  standard: 0.10,
  basic: 0.05,
} as const;

function getDiscount(customerType: CustomerType): number {
  return DISCOUNT_RATES[customerType] ?? 0;
}
```

### Strategy 5: Discriminated Unions

**When to apply:** Multiple booleans, optional properties that never coexist, type guards scattered through code

Refactor to discriminated unions when you see:

1. **Multiple booleans determining behavior** - Replace `isX`, `isY` flags with single discriminant
2. **Many optional properties that never coexist** - `data?`, `error?`, `loading?` -> union of states
3. **Type guards/assertions in conditionals** - `if ('prop' in obj)` or `as Type` -> discriminated union
4. **String/enum checks scattered through code** - Centralize into discriminant property

**Process:**
1. Identify mutually exclusive states or behaviors
2. Create union type with common discriminant property
3. Use literal types for discriminant (`kind`, `type`, `status`)
4. Replace conditionals with discriminant checks
5. Leverage exhaustiveness checking

**Pattern:**
```typescript
// Instead of:
type T = { typeA?: X; typeB?: Y; flag: boolean };

// Use:
type T = { kind: "a"; data: X } | { kind: "b"; data: Y };
```

**Discriminant property:** Common literal-typed field (`kind`, `type`, `status`) enabling automatic narrowing.

**Benefits:** Type safety, exhaustiveness checking, no assertions, better autocomplete.

**Example:**
```typescript
// Before - Multiple optional properties
type ApiResponse = {
  data?: User;
  error?: string;
  loading?: boolean;
};

function handleResponse(response: ApiResponse) {
  if (response.loading) {
    showSpinner();
  } else if (response.error) {
    showError(response.error); // Could be undefined!
  } else if (response.data) {
    showUser(response.data); // Could be undefined!
  }
}

// After - Discriminated union
type ApiResponse =
  | { status: "loading" }
  | { status: "error"; error: string }
  | { status: "success"; data: User };

function handleResponse(response: ApiResponse): void {
  switch (response.status) {
    case "loading":
      return showSpinner();
    case "error":
      return showError(response.error); // TypeScript knows error exists
    case "success":
      return showUser(response.data); // TypeScript knows data exists
  }
  // Exhaustiveness check - TypeScript will error if we miss a case
}
```

**Example with boolean flags:**
```typescript
// Before - Boolean flags
type FormState = {
  isSubmitting: boolean;
  isSuccess: boolean;
  isError: boolean;
  errorMessage?: string;
};

// After - Discriminated union
type FormState =
  | { status: "idle" }
  | { status: "submitting" }
  | { status: "success" }
  | { status: "error"; message: string };
```

---

## Review Scenarios

**Pre-Commit:** Quick check, critical issues only, "Good" or better score
**Refactoring:** Deep dive, all priorities, "Excellent" score + pattern learning
**Alignment:** Verify architecture compliance, module boundaries respected

## Workflow

**Iteration:** Fix critical -> important -> minor. Re-review after changes.

```
Write Code -> Review -> Refactor -> Review Again -> Commit
    ^________________________________________________|
```
