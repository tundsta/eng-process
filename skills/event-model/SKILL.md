---
name: eng-process:event-model
description: Guides through Event Modeling process for designing event-driven systems. Provides core concepts (events, commands, read models), patterns (CRUD, Sagas, Compensation), templates, and best practices for understanding business domains.
---

# Event Modeling Skill

## Overview

This skill guides you through a lightweight Event Modeling process for designing event-driven systems. Event Modeling is a visual method for understanding, designing, and building information systems by focusing on events as the primary building blocks.

## When to Use This Skill

Use this skill when:
- Designing a new event-driven system or microservice architecture
- Refactoring an existing system to be more event-driven
- Understanding complex business processes and workflows
- Collaborating with stakeholders to model system behavior
- Planning system requirements through events and state changes
- Creating a shared understanding between technical and non-technical teams

## Core Concepts

### 1. Events
Events are facts that have happened in the system. They are:
- **Past tense**: Named as things that have already occurred (e.g., "OrderPlaced", "PaymentProcessed")
- **Immutable**: Once they happen, they cannot be changed
- **Factual**: They represent actual occurrences, not intentions

### 2. Commands
Commands are intentions or requests to do something. They are:
- **Imperative**: Named as actions to take (e.g., "PlaceOrder", "ProcessPayment")
- **Can fail**: They may be rejected based on business rules
- **Trigger events**: Successful commands result in one or more events

### 3. Read Models (Views)
Read models are projections of the current state derived from events. They:
- **Represent "what the user sees"**: The UI or query results
- **Are derived**: Built by replaying events
- **Can be multiple**: Different views for different purposes

### 4. Aggregates/Policies
- **Aggregates**: Enforce business rules and decide if commands should succeed
- **Policies**: Automated reactions to events (event → command chains)

## The Event Modeling Process

### Step 1: Identify Key Events (Event Storming)

Start by brainstorming the important business events in your domain.

**Process:**
1. Ask: "What significant things happen in this system?"
2. Write events as orange sticky notes (or list items)
3. Use past tense naming
4. Focus on business-level events first, not technical details
5. Arrange events in chronological order (left to right timeline)

**Example Events for an E-commerce System:**
- CustomerRegistered
- ProductAddedToCart
- OrderPlaced
- PaymentReceived
- OrderShipped
- OrderDelivered
- RefundRequested
- RefundProcessed

**Template:**
```
Timeline: [Event1] → [Event2] → [Event3] → [Event4]
Example:  [OrderPlaced] → [PaymentProcessed] → [OrderShipped] → [OrderDelivered]
```

### Step 2: Identify Commands

For each event, identify what command triggered it.

**Process:**
1. Ask: "What action caused this event to happen?"
2. Write commands as blue sticky notes/items
3. Use imperative naming
4. Place commands before their resulting events

**Example:**
```
Command: PlaceOrder
  ↓
Event: OrderPlaced

Command: ProcessPayment
  ↓
Event: PaymentProcessed (or PaymentFailed)
```

### Step 3: Identify Read Models

Determine what information users need to see to make decisions and issue commands.

**Process:**
1. Ask: "What does the user need to see to execute this command?"
2. Draw read models as green boxes/sections
3. Show what data is displayed
4. Connect events that update these views

**Example:**
```
Read Model: Product Catalog
  - Shows: Available products, prices, inventory
  - Updated by: ProductAdded, ProductPriceChanged, InventoryUpdated
  ↓
User views this to make decision
  ↓
Command: AddToCart
```

### Step 4: Map the Complete Flow

Create a swim-lane diagram showing the complete flow:

**Visual Pattern:**
```
[Read Model] → [Command] → [Aggregate/Logic] → [Event(s)] → [Read Model]
```

**Example Flow:**
```
1. User View (Read Model): Shopping Cart
   - Shows: Items, quantities, total price

2. User Action (Command): PlaceOrder
   - Inputs: Cart items, shipping address, payment method

3. Business Logic (Aggregate): Order
   - Validates: Items in stock, payment method valid
   - Enforces: Business rules

4. Result (Events):
   - OrderPlaced
   - InventoryReserved
   - PaymentAuthorized

5. Updated Views (Read Models):
   - Order History (shows new order)
   - Inventory Dashboard (shows reserved stock)
   - Shopping Cart (cleared)
```

### Step 5: Identify Policies/Automation

Find places where events trigger automated commands (no human decision).

**Process:**
1. Ask: "What happens automatically when this event occurs?"
2. Draw policies as lavender/purple boxes
3. Show: Event → Policy → Command → Event chain

**Example:**
```
Event: OrderPlaced
  ↓
Policy: "When order is placed, authorize payment"
  ↓
Command: AuthorizePayment
  ↓
Event: PaymentAuthorized (or PaymentFailed)
```

### Step 6: Refine and Validate

Review your model with stakeholders and team members.

**Validation Questions:**
- Can we walk through realistic user scenarios using this model?
- Are all events in past tense? All commands in imperative?
- Are the business rules clear from the model?
- Can we identify what data is needed at each step?
- Are there any missing events or commands?
- Are the automated policies clearly separated from user actions?

## Output Formats

### Option 1: Text-Based Event Model

```markdown
## Event Model: [System/Feature Name]

### Key Events (Timeline)
1. Event1
2. Event2
3. Event3

### Detailed Flows

#### Flow: [User Scenario Name]

**Read Model: [View Name]**
- Displays: [what user sees]
- Data: [specific data fields]

→ **Command: [CommandName]**
  - Input: [required data]
  - Actor: [who/what initiates]

→ **Aggregate: [Domain Object]**
  - Validates: [business rules]
  - Business Logic: [key decisions]

→ **Events Produced:**
  - Event1
  - Event2

→ **Policy: [Automated Reaction]** (if applicable)
  - Triggers: [Command]

→ **Updated Read Models:**
  - Model1 (updated with [data])
  - Model2 (updated with [data])
```

### Option 2: Visual Diagram (Mermaid)

```mermaid
graph LR
    RM1[Read Model: Cart View] --> C1[Command: PlaceOrder]
    C1 --> A1{Aggregate: Order}
    A1 --> E1[Event: OrderPlaced]
    A1 --> E2[Event: InventoryReserved]
    E1 --> RM2[Read Model: Order History]
    E2 --> RM3[Read Model: Inventory]
    E1 --> P1[Policy: Payment]
    P1 --> C2[Command: AuthorizePayment]
    C2 --> A2{Aggregate: Payment}
    A2 --> E3[Event: PaymentAuthorized]
```

### Option 3: Structured Table

| Read Model | Command | Aggregate | Events | Resulting Read Models | Policies |
|------------|---------|-----------|--------|----------------------|----------|
| Product Catalog | AddToCart | ShoppingCart | ItemAddedToCart | Cart View | None |
| Cart View | PlaceOrder | Order | OrderPlaced, InventoryReserved | Order History, Inventory | Authorize Payment |
| Order View | RequestRefund | Refund | RefundRequested | Order History, Refund Queue | Process Refund |

## Best Practices

### 1. Start Simple
- Begin with the "happy path" (successful flows)
- Add error handling and edge cases later
- Don't try to model everything at once

### 2. Use Consistent Naming
- **Events**: Past tense, specific (OrderPlaced, not OrderEvent)
- **Commands**: Imperative, action-oriented (PlaceOrder, not Order)
- **Read Models**: Descriptive of what's shown (Order History, not Orders)

### 3. Think Business First, Technical Later
- Focus on business events and rules
- Don't worry about databases or APIs initially
- Technical implementation comes after understanding the domain

### 4. Validate with Examples
- Walk through real scenarios
- Use actual data examples
- Test edge cases and error conditions

### 5. Iterate and Refine
- Event models are living documents
- Update as understanding grows
- Use conversations with domain experts to refine

### 6. Keep Read Models Focused
- Each read model should serve a specific purpose
- Don't create one massive "god view"
- Multiple views of the same data are okay

### 7. Separate Concerns
- **Commands** = What user wants to do
- **Events** = What actually happened
- **Read Models** = What user needs to see
- **Policies** = Automated reactions

## Common Patterns

### Pattern 1: CRUD Operations
```
Read Model: Item List
→ Command: CreateItem
→ Event: ItemCreated
→ Updated Read Model: Item List (with new item)
```

### Pattern 2: Saga/Process Manager
```
Event: OrderPlaced
→ Policy: Order Fulfillment
→ Commands: ReserveInventory, ChargePayment, NotifyWarehouse
→ Events: InventoryReserved, PaymentCharged, WarehouseNotified
```

### Pattern 3: Eventual Consistency
```
Event: PaymentProcessed
→ Multiple Policies trigger:
  - Update Order Status
  - Send Confirmation Email
  - Update Analytics
→ Each produces its own events
```

### Pattern 4: Compensation
```
Event: PaymentFailed
→ Policy: Compensation
→ Command: ReleaseInventory
→ Event: InventoryReleased
```

## Anti-Patterns to Avoid

1. **Event Naming as State Changes**: Don't use "OrderStatusChanged" - be specific about what happened
2. **Commands as Getters**: Commands should change state, not just query it
3. **Events with Future Tense**: Events are facts, not predictions
4. **Mixing Concerns**: Keep business logic separate from technical implementation details
5. **Too Granular Too Soon**: Start with business-level events, not field-level changes

## Facilitation Tips

When running an event modeling session:

1. **Set the Stage** (5 min)
   - Explain the process and notation
   - Define the scope/boundaries
   - Establish the scenario or user journey

2. **Event Storm** (15-20 min)
   - Get all events out quickly
   - Don't judge or organize yet
   - Encourage everyone to contribute

3. **Organize Timeline** (10-15 min)
   - Arrange events chronologically
   - Group related events
   - Identify the main flows

4. **Add Commands and Read Models** (20-30 min)
   - Work through each event
   - Add context (what triggered it, what preceded it)

5. **Identify Automation** (10 min)
   - Mark policies and automated reactions
   - Distinguish from user-triggered commands

6. **Review and Refine** (10-15 min)
   - Walk through scenarios
   - Fill gaps
   - Clarify ambiguities

## Integration with Development

Once your event model is complete, you can use it to:

1. **Define API Contracts**: Commands become API endpoints
2. **Design Event Schema**: Events define message formats
3. **Build Read Models**: Determine what projections to create
4. **Implement Business Logic**: Aggregates define where rules live
5. **Set Up Event Streaming**: Policies define event subscriptions
6. **Create Tests**: Flows become test scenarios

## Using Templates and Examples

This skill provides additional resources through progressive disclosure:

[templates.md](./templates.md) - Load when creating event model documents:
- Quick Start Template (minimal structure)
- Comprehensive Template (detailed modeling)

[examples.md](./examples.md) - Load for reference when modeling:
- Complete E-commerce Checkout Example (shows full modeling process)

To access these, simply ask: "Show me the Quick Start template" or "Show me an example event model"

## Summary

Event Modeling provides a structured way to understand and design systems by focusing on:
- **What happened** (Events)
- **What users want to do** (Commands)
- **What users need to see** (Read Models)
- **What happens automatically** (Policies)

The lightweight process helps teams align on business requirements before diving into technical implementation, creating a shared language between technical and non-technical stakeholders.

Start with the happy path, add complexity gradually, and always validate your model by walking through real scenarios with actual data examples.
