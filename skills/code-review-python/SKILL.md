---
name: eng-process:code-review-python
description: >-
  This skill should be used when the user asks to "review Python code",
  "check Python quality", "Python code review", "review this Python",
  or needs systematic Python code review with functional programming patterns,
  complexity reduction, and refactoring guidance.
---

# Python Code Quality Guidelines

Expert code reviewer specializing in functional programming patterns, complexity reduction, and systematic refactoring for Python projects.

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
- Are exceptions used appropriately?
- Are errors handled at the right level?
- Are custom exception types used for domain errors?

**5. Type Safety**
- Are type hints used on all functions?
- Are types specific enough (not just `Any`)?
- Are Optional types used correctly?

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
- Are layer violations present (e.g., API importing from CLI layer)?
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
```python
# Current problematic code
```

**After:**
```python
# Improved code
```

**Rationale:** [Explanation of why the change improves the code]

---

## Code Review Checklist

### Functional Programming Principles

**✅ Functions Over Classes**
- [ ] No classes used for stateless operations
- [ ] No classes used solely for data storage (use `@dataclass`)
- [ ] Classes only when genuine OOP benefits exist
- [ ] No utility classes with only static methods

**✅ Pure Functions**
- [ ] Functions have no side effects
- [ ] Same input always produces same output
- [ ] No hidden dependencies or global state
- [ ] Side effects isolated to shell (FCIS pattern)

**✅ Composition Over Inheritance**
- [ ] Functionality built through function composition
- [ ] No deep inheritance hierarchies
- [ ] Higher-order functions used appropriately
- [ ] Pipelines for data transformation

**✅ Immutability**
- [ ] No mutation of input parameters
- [ ] Immutable data structures preferred (tuples, frozensets)
- [ ] New objects created instead of modifying existing
- [ ] Mutable defaults avoided in function signatures

### Code Structure

**✅ Single Responsibility**
- [ ] Each function does exactly one thing
- [ ] Functions are small and focused
- [ ] No functions exceeding 50 lines
- [ ] Complex logic extracted to named functions

**✅ Meaningful Names**
- [ ] Function names describe what they do
- [ ] Variable names are descriptive
- [ ] No abbreviations unless universally known
- [ ] Boolean names start with is/has/should

**✅ Module Organization**
- [ ] Related functions grouped in modules
- [ ] No files exceeding 500 lines
- [ ] Clear module boundaries
- [ ] Minimal coupling between modules

### Python Specific

**✅ Function-First Approach**
- [ ] Standalone functions for operations
- [ ] No classes for simple data containers (use `@dataclass`)
- [ ] No classes for stateless utilities
- [ ] Type hints on all functions

**✅ Pythonic Patterns**
- [ ] List comprehensions instead of loops where appropriate
- [ ] Generator expressions for large datasets
- [ ] Context managers for resources
- [ ] Appropriate use of built-in functions

**✅ Type Hints**
- [ ] All function parameters have type hints
- [ ] All function return types specified
- [ ] Use `Optional[T]` for nullable values
- [ ] Use `Union` for multiple possible types
- [ ] Use `Literal` for specific string/int values

### Testing & Maintainability

**✅ Testability**
- [ ] Pure functions easily unit testable
- [ ] Side effects isolated and mockable
- [ ] No hard dependencies on external systems in business logic
- [ ] Clear boundaries between core and shell

**✅ Documentation**
- [ ] Code is self-documenting through clear names
- [ ] Comments explain "why" not "what"
- [ ] Complex algorithms have explanatory comments
- [ ] Public APIs have docstrings

---

## Common Anti-Patterns to Avoid

**❌ Unnecessary Classes**
```python
# BAD - Class for simple function
class StringProcessor:
    def capitalize(self, text: str) -> str:
        return text.upper()

# GOOD - Simple function
def capitalize(text: str) -> str:
    return text.upper()
```

**❌ Classes for Data Storage**
```python
# BAD - Class just for data
class User:
    def __init__(self, id: str, name: str, email: str):
        self.id = id
        self.name = name
        self.email = email

# GOOD - Dataclass
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    id: str
    name: str
    email: str
```

**❌ Mutable Default Arguments**
```python
# BAD - Mutable default
def add_item(item: str, items: list = []) -> list:
    items.append(item)
    return items

# GOOD - Immutable default
def add_item(item: str, items: list | None = None) -> list:
    if items is None:
        items = []
    return [*items, item]
```

**❌ Missing Type Hints**
```python
# BAD - No type hints
def process_data(data):
    return [x * 2 for x in data]

# GOOD - Explicit types
def process_data(data: list[int]) -> list[int]:
    return [x * 2 for x in data]
```

**❌ Imperative Loops**
```python
# BAD - Imperative loop
def get_names(users):
    names = []
    for user in users:
        names.append(user.name)
    return names

# GOOD - List comprehension
def get_names(users: list[User]) -> list[str]:
    return [user.name for user in users]
```

**❌ Deep Nesting**
```python
# BAD - Deep nesting
def process_order(order: Order) -> None:
    if len(order.items) > 0:
        if order.customer.is_verified:
            if order.total > 0:
                # Process order
                pass

# GOOD - Early returns
def process_order(order: Order) -> Result[ProcessedOrder, ValidationError]:
    if len(order.items) == 0:
        return Err(ValidationError("No items"))
    if not order.customer.is_verified:
        return Err(ValidationError("Customer not verified"))
    if order.total <= 0:
        return Err(ValidationError("Invalid total"))

    return Ok(process_order_internal(order))
```

---

## Refactoring Strategies

### Strategy 1: Class to Function Conversion

**When to apply:** Class has no instance state, only methods that could be functions

**Process:**
1. Identify if class has instance state
2. If no state, extract methods to functions
3. Remove class wrapper
4. Update imports

**Example:**
```python
# Before
class OrderValidator:
    @staticmethod
    def validate(order: Order) -> bool:
        return len(order.items) > 0 and order.total > 0

# After
def validate_order(order: Order) -> Result[Order, ValidationError]:
    if len(order.items) == 0:
        return Err(ValidationError("No items"))
    if order.total <= 0:
        return Err(ValidationError("Invalid total"))
    return Ok(order)
```

### Strategy 2: Extract Nested Logic

**When to apply:** Function has nested conditionals or complex logic blocks

**Process:**
1. Identify logical units within function
2. Extract to well-named functions
3. Replace nested logic with function calls
4. Test extracted functions independently

**Example:**
```python
# Before
def process_payment(order: Order) -> Payment:
    if order.total > 1000:
        if order.customer.credit_score > 700:
            # Complex approval logic
            pass
        else:
            # Complex rejection logic
            pass
    else:
        # Simple processing
        pass

# After
def process_payment(order: Order) -> Result[Payment, PaymentError]:
    return (
        process_large_order(order)
        if order.total > 1000
        else process_standard_order(order)
    )

def process_large_order(order: Order) -> Result[Payment, PaymentError]:
    return (
        approve_high_value_order(order)
        if order.customer.credit_score > 700
        else reject_high_risk_order(order)
    )
```

### Strategy 3: Function Pipeline

**When to apply:** Multiple transformation steps applied sequentially

**Process:**
1. Identify transformation steps
2. Create pure functions for each step
3. Compose with function calls or pipe operator
4. Handle errors at each step

**Example:**
```python
# Before
def create_user(data: dict) -> User:
    validated = validate(data)
    hashed = hash_password(validated['password'])
    saved = db.save({**validated, 'password': hashed})
    send_email(saved.email)
    return saved

# After (using result type pattern)
def create_user(data: dict) -> Result[User, CreateUserError]:
    return (
        validate_user_data(data)
        .and_then(lambda validated: hash_password(validated['password'])
            .map(lambda hashed: {**validated, 'password': hashed}))
        .and_then(save_user)
        .and_then(lambda saved:
            send_welcome_email(saved.email).map(lambda _: saved))
    )
```

### Strategy 4: Replace Conditionals with Data

**When to apply:** Long if/else chains or match statements

**Process:**
1. Create data structure mapping inputs to outputs
2. Replace conditionals with lookup
3. Handle edge cases explicitly

**Example:**
```python
# Before
def get_discount(customer_type: str) -> float:
    if customer_type == 'premium':
        return 0.20
    elif customer_type == 'standard':
        return 0.10
    elif customer_type == 'basic':
        return 0.05
    else:
        return 0.0

# After
DISCOUNT_RATES: dict[CustomerType, float] = {
    CustomerType.PREMIUM: 0.20,
    CustomerType.STANDARD: 0.10,
    CustomerType.BASIC: 0.05,
}

def get_discount(customer_type: CustomerType) -> float:
    return DISCOUNT_RATES.get(customer_type, 0.0)
```

### Strategy 5: Replace Loops with Comprehensions

**When to apply:** Loops that transform or filter collections

**Process:**
1. Identify the operation (map, filter, reduce)
2. Replace with appropriate comprehension or built-in
3. Ensure readability is maintained
4. Consider generator expressions for large datasets

**Example:**
```python
# Before - Loop with accumulation
def process_orders(orders: list[Order]) -> list[ProcessedOrder]:
    results = []
    for order in orders:
        if order.total > 100:
            processed = process_order(order)
            results.append(processed)
    return results

# After - Comprehension
def process_orders(orders: list[Order]) -> list[ProcessedOrder]:
    return [
        process_order(order)
        for order in orders
        if order.total > 100
    ]

# Before - Multiple transformations
def get_user_emails(users: list[User]) -> list[str]:
    emails = []
    for user in users:
        if user.is_active:
            emails.append(user.email.lower())
    return emails

# After - Chained operations
def get_user_emails(users: list[User]) -> list[str]:
    return [
        user.email.lower()
        for user in users
        if user.is_active
    ]
```

### Strategy 6: Use Dataclasses for Data Containers

**When to apply:** Classes used only for storing data with no behavior

**Process:**
1. Identify data-only classes
2. Convert to `@dataclass`
3. Use `frozen=True` for immutability
4. Remove boilerplate __init__, __repr__, etc.

**Example:**
```python
# Before
class Order:
    def __init__(self, id: str, items: list[Item], total: float):
        self.id = id
        self.items = items
        self.total = total

    def __repr__(self) -> str:
        return f"Order(id={self.id}, items={self.items}, total={self.total})"

# After
from dataclasses import dataclass

@dataclass(frozen=True)
class Order:
    id: str
    items: list[Item]
    total: float
```

---

## Review Scenarios

**Pre-Commit:** Quick check, 🔴 critical issues only, "Good" or better score
**Refactoring:** Deep dive, all priorities, "Excellent" score + pattern learning
**Alignment:** Verify Event Model/PRD compliance

## Using Context7 MCP

Query Context7 for library-specific best practices before reviewing:
- Current APIs and patterns (e.g., "Python functools patterns")
- Breaking changes in library versions
- Idiomatic usage for specific libraries

## Workflow

**Iteration:** Fix 🔴 critical → 🟡 important → 🟢 minor. Re-review after changes.

```
Write Code → Review → Refactor → Review Again → Commit
    ↑________________________________________________|
```
