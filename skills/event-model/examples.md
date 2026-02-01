# Event Modeling Examples

This file contains complete examples of event models to demonstrate the process and output format.

---

## Example: Complete E-commerce Checkout

This example demonstrates a full event modeling process for an e-commerce checkout flow.

```markdown
# Event Model: Simple E-commerce Checkout

## Context
Model the checkout process from cart to order confirmation.

## Events Timeline
1. ItemAddedToCart
2. ItemRemovedFromCart
3. CheckoutInitiated
4. ShippingAddressProvided
5. PaymentMethodSelected
6. OrderPlaced
7. PaymentProcessed
8. OrderConfirmed
9. ConfirmationEmailSent

## Flow: Complete Purchase

### 1. Add Items to Cart

**Read Model: Product Catalog**
- Shows: Products, prices, stock availability

→ **Command: AddItemToCart**
  - Input: ProductId, Quantity
  - Actor: Customer

→ **Aggregate: ShoppingCart**
  - Validates: Product exists, quantity available
  - Business Rule: Max 10 of same item

→ **Event: ItemAddedToCart**
  - Data: CartId, ProductId, Quantity, Price

→ **Updated Read Model: Cart View**
  - Shows: Cart items, subtotal

### 2. Proceed to Checkout

**Read Model: Cart View**
- Shows: Cart items, subtotal

→ **Command: InitiateCheckout**
  - Input: CartId
  - Actor: Customer

→ **Aggregate: Checkout**
  - Validates: Cart not empty, items still in stock
  - Business Rule: All items must be available

→ **Event: CheckoutInitiated**
  - Data: CheckoutId, CartId, Items[]

→ **Updated Read Model: Checkout Form**
  - Shows: Items, shipping form, payment form

### 3. Complete Order

**Read Model: Checkout Form**
- Shows: Order summary, shipping and payment forms

→ **Command: PlaceOrder**
  - Input: ShippingAddress, PaymentMethod
  - Actor: Customer

→ **Aggregate: Order**
  - Validates: Address valid, payment method valid
  - Business Rules:
    - All items still available
    - Total matches expected amount

→ **Events: OrderPlaced, InventoryReserved**
  - OrderPlaced: OrderId, CustomerId, Items[], Total, Timestamp
  - InventoryReserved: OrderId, ProductId[], Quantities[]

→ **Policy: Payment Processing**
  - Triggered by: OrderPlaced

→ **Command: ProcessPayment**
  - Input: OrderId, PaymentMethod, Amount

→ **Aggregate: Payment**
  - Validates: Sufficient funds, payment method active
  - External: Payment gateway call

→ **Events: PaymentProcessed, OrderConfirmed**
  - PaymentProcessed: PaymentId, OrderId, Amount, Timestamp
  - OrderConfirmed: OrderId, ConfirmationNumber

→ **Policy: Notification**
  - Triggered by: OrderConfirmed

→ **Command: SendConfirmationEmail**
  - Input: OrderId, CustomerEmail

→ **Event: ConfirmationEmailSent**

→ **Updated Read Models:**
  - Order History (new order appears)
  - Cart View (cleared)
  - Inventory Dashboard (stock reduced)

## Error Scenarios

### Payment Fails

**Event: PaymentFailed**
- Data: OrderId, Reason

→ **Policy: Compensation**

→ **Command: ReleaseInventory**
  - Input: OrderId

→ **Event: InventoryReleased**

→ **Updated Read Models:**
  - Order History (shows payment failed status)
  - Cart View (items restored)

## Open Questions
- How long do we hold inventory reservation?
- What happens if email sending fails?
- Do we need order status checking?
```

---

## Key Takeaways from This Example

### Complete Flow Pattern
```
Read Model → Command → Aggregate → Events → Policies → Commands → ...
```

### Error Handling
Notice how `PaymentFailed` triggers a compensation policy that releases inventory. This demonstrates:
- Events for failure scenarios
- Compensation patterns
- State rollback through events

### Policy Chains
The example shows two automated policies:
1. **Payment Processing**: OrderPlaced → ProcessPayment
2. **Notification**: OrderConfirmed → SendConfirmationEmail

### Multiple Event Production
When PlaceOrder succeeds, it produces TWO events:
- `OrderPlaced` (main business event)
- `InventoryReserved` (side effect)

This demonstrates how a single command can result in multiple domain events.

### Read Model Updates
Track how read models evolve:
- **Product Catalog** → input to AddToCart
- **Cart View** → updated by ItemAddedToCart, input to InitiateCheckout
- **Checkout Form** → updated by CheckoutInitiated, input to PlaceOrder
- **Order History** → updated by OrderPlaced, OrderConfirmed, PaymentFailed
- **Inventory Dashboard** → updated by InventoryReserved, InventoryReleased
