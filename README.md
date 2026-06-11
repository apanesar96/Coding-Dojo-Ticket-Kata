# Coding-Dojo-Ticket-Kata
# Event Ticketing Kata

A TDD kata designed to surface design decisions, code smells, and refactoring opportunities. Each round introduces a small requirement change that creates disproportionate design pressure on existing code.

**Format:** Work through each round in order. Complete one round before reading the next. After each round, pause and review: what's bothering you about the code?

---

## Starting Interface

Begin with this interface. Primitive types are intentional — the domain will emerge through the rounds.

**C#**
```csharp
public double CalculateTicketPrice(string ticketName, double price, int quantity);
```

**TypeScript**
```typescript
calculateTicketPrice(ticketName: string, price: number, quantity: number): number;
```

**Python**
```python
def calculate_ticket_price(ticket_name: str, price: float, quantity: int) -> float:
```

---

## Round 1 — Single Ticket Type

An event sells **General Admission** tickets at **£25.00** each.

A customer creates an order, adds tickets, and gets a total.

### Acceptance Criteria

- An order with 1 General Admission ticket has a total of £25.00.
- An order with 3 General Admission tickets has a total of £75.00.
- An order with 0 tickets has a total of £0.00.

---

## Round 2 — Multiple Ticket Types

The event now sells three ticket types:

| Ticket Type       | Price   |
|-------------------|---------|
| General Admission | £25.00  |
| VIP               | £50.00  |
| Early Bird        | £15.00  |

A single order can contain a mix of ticket types.

### Acceptance Criteria

- An order with 2 General Admission and 1 VIP has a total of £100.00.
- An order with 1 of each type has a total of £90.00.
- An order with 4 Early Bird tickets has a total of £60.00.

---

## Round 3 — Quantity Limits

Each ticket type has a maximum number of tickets available across all orders:

| Ticket Type       | Price   | Available |
|-------------------|---------|-----------|
| General Admission | £25.00  | 200       |
| VIP               | £50.00  | 50        |
| Early Bird        | £15.00  | 100       |

Once a ticket type is sold out, no more can be added to any order.

### Acceptance Criteria

- Ordering 50 VIP tickets succeeds.
- Ordering 51 VIP tickets fails.
- If 48 VIP tickets have already been sold, ordering 2 succeeds but ordering 3 fails.
- Selling out VIP does not affect General Admission availability.

---

## Round 4 — Group Discount

A group discount applies when a customer orders **5 or more tickets of the same type** in a single order. The discount is **10% off those tickets**.

The discount applies per ticket type independently. If an order has 6 General Admission and 2 VIP, the discount applies only to the General Admission tickets.

### Acceptance Criteria

- 4 General Admission tickets: total is £100.00 (no discount).
- 5 General Admission tickets: total is £112.50 (£125.00 minus 10%).
- 6 General Admission and 2 VIP: total is £235.00 (£150.00 minus 10% = £135.00, plus £100.00).
- 3 VIP and 3 Early Bird: total is £195.00 (no discount on either, both under 5).

---

## Round 5 — Booking Fee and Surcharge

Every order now has two additional charges applied **after** the discount:

1. **Booking fee:** £2.50 per ticket (applied to every ticket regardless of type).
2. **Payment processing surcharge:** 3% of the order subtotal (subtotal = discounted ticket total + booking fees).

### Acceptance Criteria

- 1 General Admission ticket:
  - Tickets: £25.00
  - Booking fee: £2.50
  - Subtotal: £27.50
  - Surcharge (3%): £0.83
  - **Total: £28.33**

- 5 General Admission tickets:
  - Tickets: £112.50 (after 10% group discount)
  - Booking fee: £12.50 (5 × £2.50)
  - Subtotal: £125.00
  - Surcharge (3%): £3.75
  - **Total: £128.75**

- 2 VIP and 5 Early Bird:
  - VIP: £100.00 (no discount, under 5)
  - Early Bird: £67.50 (£75.00 minus 10%)
  - Booking fee: £17.50 (7 × £2.50)
  - Subtotal: £185.00
  - Surcharge (3%): £5.55
  - **Total: £190.55**

All monetary values are rounded to 2 decimal places. Round at the end, not at intermediate steps.

---

## Round 6 (Stretch) — Promo Codes

A customer can apply **one** promo code per order. The promo code discount is applied **before** booking fees and surcharge.

The available promo codes are:

| Code       | Effect                               |
|------------|--------------------------------------|
| SAVE5      | £5.00 off the ticket total           |
| DISCOUNT15 | 15% off the ticket total             |
| VIP2FOR1   | Buy 2 VIP tickets, get 1 free       |

Promo code discounts stack with the group discount. The group discount is applied first, then the promo code.

A promo code cannot reduce the ticket total below £0.00.

### Acceptance Criteria

- **SAVE5** on 1 General Admission:
  - Tickets: £25.00 → after promo: £20.00
  - Booking fee: £2.50
  - Subtotal: £22.50
  - Surcharge: £0.68
  - **Total: £23.18**

- **DISCOUNT15** on 5 General Admission:
  - Tickets: £112.50 (group discount) → after promo: £95.63 (15% off)
  - Booking fee: £12.50
  - Subtotal: £108.13
  - Surcharge: £3.24
  - **Total: £111.37**

- **VIP2FOR1** on 3 VIP:
  - 3 VIP at £50.00 = £150.00 → after promo: £100.00 (1 free)
  - Booking fee: £7.50
  - Subtotal: £107.50
  - Surcharge: £3.23
  - **Total: £110.73**

---

## Design Discussion Prompts

Use these between rounds to guide conversation:

- **After Round 2:** Where does the price live? Is the ticket type just a label, or does it carry its own behaviour?
- **After Round 3:** Who is responsible for knowing whether tickets are available? What happens if that logic is inside the order?
- **After Round 4:** Look at the method that calculates the total. How many reasons does it have to change? What would you need to modify to add a "buy 3 get 1 free" discount?
- **After Round 5:** Is the calculation pipeline easy to follow, or is it one long method doing five things? Could you test the booking fee logic without involving discounts?
- **After Round 6:** Did the promo code fit cleanly into your existing design, or did you have to force it? What does that tell you?
