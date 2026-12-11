# Insurance Policy Management System

**Author:** Ochuko Jeffery Obavbonovbe

An object-oriented Python project that models the core operations of an insurance company: managing policy products, registering and suspending policyholders, processing premium payments, sending reminders, and charging late-payment penalties.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Features](#features)
3. [Business Rules](#business-rules)
4. [Class Overview](#class-overview)
5. [Requirements](#requirements)
6. [How to Run](#how-to-run)
7. [Demo Walkthrough](#demo-walkthrough)
8. [Sample Output](#sample-output)
9. [Error Handling](#error-handling)
10. [Design Notes](#design-notes)

---

## Project Structure

The classes are split across three module notebooks, and a fourth notebook loads them and runs the demonstration.

| File | Classes | Purpose |
|---|---|---|
| `product.ipynb` | `Product`, `ProductCatalog` | Create, update, suspend/reactivate and remove policy products |
| `policyholder.ipynb` | `Policyholder`, `PolicyholderRegistry` | Register, suspend and reactivate policyholders; enrol them on products; display account details |
| `payment.ipynb` | `Payment`, `PaymentManager` | Process payments, send reminders, apply penalties |
| `policy_management_demo.ipynb` | n/a | Loads the three modules and runs the full demonstration |

> **Important:** keep all four files in the **same folder**. The demo notebook loads the others with `%run -i`.

---

## Features

### Product management
- Create products with a name, category, monthly premium, coverage amount and description
- Update product details (`name`, `category`, `monthly_premium`, `coverage_amount`, `description`)
- Suspend and reactivate products
- Remove products using a **soft delete**: the product is marked `removed`, so past records stay intact
- Audit trail (`change_log`) of every change to a product
- Display the full catalog, optionally filtered by status

### Policyholder management
- Register policyholders with auto-generated IDs (`PH-0001`, `PH-0002`, ...)
- Prevent duplicate registrations (unique email)
- Suspend (with a reason) and reactivate policyholders, with a status log
- Block suspended policyholders from taking new policies or making payments
- Enrol policyholders on active products
- Display full account details: personal info, policies, payment history and outstanding penalties

### Payments, reminders and penalties
- Process premium payments with validation
- Keep any overpayment as **credit** toward the next billing period
- Send reminders for upcoming and overdue premiums
- Apply a one-off late-payment penalty per missed due date
- Generate unique payment IDs (`PAY-00001`, `PAY-00002`, ...)

---

## Business Rules

| Rule | Default | Configurable via |
|---|---|---|
| Billing period | 30 days | `PaymentManager(period_days=...)` |
| Grace period before a penalty applies | 7 days | `PaymentManager(grace_days=...)` |
| Late-payment penalty | 5% of the monthly premium | `PaymentManager(penalty_rate=...)` |
| Reminder window | 5 days before the due date | `PaymentManager(reminder_days=...)` |
| First premium due date | The policy start date | n/a |

**How a payment is checked:**
1. The policyholder must be **active**.
2. The policyholder must hold the product.
3. The product must be **active**.
4. The amount plus any existing credit must cover the **monthly premium plus any outstanding penalty**.

If everything passes, penalties are cleared, excess funds are stored as credit, and the next due date moves forward by one billing period.

---

## Class Overview

### `product.ipynb`

**`Product`**
- Attributes: `product_id`, `name`, `category`, `monthly_premium`, `coverage_amount`, `description`, `status` (`active` / `suspended` / `removed`), `created_on`, `change_log`
- Methods: `is_active()`, `suspend()`, `reactivate()`, `remove()`, `update(**changes)`, `__str__()`

**`ProductCatalog`**
- Methods: `create_product()`, `get_product()`, `update_product()`, `suspend_product()`, `reactivate_product()`, `remove_product()`, `list_products()`, `display_catalog()`

### `policyholder.ipynb`

**`Policyholder`**
- Attributes: `holder_id`, `name`, `email`, `phone`, `address`, `registered_on`, `status`, `subscriptions`, `payment_history`, `status_log`
- Methods: `is_active()`, `suspend()`, `reactivate()`, `subscribe()`, `record_payment()`, `total_outstanding()`, `display_account()`

**`PolicyholderRegistry`**
- Methods: `register()`, `get_holder()`, `suspend()`, `reactivate()`, `list_holders()`

### `payment.ipynb`

**`Payment`**
- Attributes: `payment_id`, `holder_id`, `product_id`, `product_name`, `amount`, `premium_portion`, `penalty_portion`, `payment_date`, `method`

**`PaymentManager`**
- Methods: `process_payment()`, `send_reminders()`, `apply_penalties()`
- Stores: `payments`, `reminders`, `penalties`

---

## Requirements

- Python 3.8 or later (developed on Python 3.13)
- Jupyter Notebook or JupyterLab (or Anaconda)
- No third-party packages; only the standard library (`datetime`, `itertools`) is used

---

## How to Run

1. Put `product.ipynb`, `policyholder.ipynb`, `payment.ipynb` and `policy_management_demo.ipynb` in one folder.
2. Open a terminal in that folder and start Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open `policy_management_demo.ipynb`.
4. Run **Kernel → Restart & Run All**.

The first code cell loads the modules:

```python
%run -i product.ipynb
%run -i policyholder.ipynb
%run -i payment.ipynb
```

---

## Demo Walkthrough

`policy_management_demo.ipynb` runs through six steps:

| Step | What it demonstrates |
|---|---|
| 1. Load modules | Loads the three class notebooks |
| 2. Manage products | Creates five products, updates AutoShield's premium (₦12,000 → ₦13,500), suspends Home Guard, removes Travel Lite |
| 3. Policyholders | Registers three policyholders, suspends one for incomplete KYC, shows the suspended holder being blocked from taking a policy, then reactivates them |
| 4. Enrol and pay | Enrols the holders, processes two successful payments and rejects an underpayment |
| 5. Reminders and penalties | Simulates 28 December 2026: sends reminders, applies a ₦675 penalty to the overdue holder, who then settles premium plus penalty |
| 6. Account details | Displays full account details for the policyholders who paid |

### Products used in the demo

| ID | Name | Category | Premium/month | Cover | Final status |
|---|---|---|---|---|---|
| PRD-001 | Health Plus | Health | ₦15,000 | ₦5,000,000 | active |
| PRD-002 | Life Secure | Life | ₦25,000 | ₦20,000,000 | active |
| PRD-003 | AutoShield | Motor | ₦13,500 (updated) | ₦3,000,000 | active |
| PRD-004 | Home Guard | Property | ₦8,000 | ₦10,000,000 | suspended |
| PRD-005 | Travel Lite | Travel | ₦3,000 | ₦1,000,000 | removed |

### Policyholders used in the demo

| ID | Name | Policy | Scenario |
|---|---|---|---|
| PH-0001 | Adaeze Okonkwo | Health Plus | Pays on time by card |
| PH-0002 | Tunde Bakare | Health Plus | Pays on time by bank transfer |
| PH-0003 | Ngozi Eze | AutoShield | Suspended then reactivated, underpays (rejected), pays late and is charged a penalty |

---

## Sample Output

**Late-payment penalty (28 December 2026):**

```
--- Reminders ---
REMINDER: Dear Adaeze Okonkwo, your Health Plus premium of ₦15,000.00 is due on 2026-12-31 (in 3 days).
REMINDER: Dear Tunde Bakare, your Health Plus premium of ₦15,000.00 is due on 2026-12-31 (in 3 days).
OVERDUE: Dear Ngozi Eze, your AutoShield premium of ₦13,500.00 was due on 2026-12-01 (27 days ago). Please pay now.

--- Penalties ---
PENALTY: Ngozi Eze charged ₦675.00 on AutoShield (premium due 2026-12-01, 27 days late).
```

**Account details:**

```
==============================================================================
ACCOUNT DETAILS
==============================================================================
Policyholder : Adaeze Okonkwo (PH-0001)
Status       : active
Email / Phone: adaeze.okonkwo@example.com / 08031234567
Address      : 12 Allen Avenue, Ikeja, Lagos

Policies:
  - Health Plus (PRD-001) | premium ₦15,000.00/month | cover ₦5,000,000.00
      started 2026-12-01 | next due 2026-12-31 | total paid ₦15,000.00 | penalties owed ₦0.00 | credit ₦0.00

Payment history:
  PAY-00001 | 2026-12-01 | ₦ 15,000.00 | Health Plus premium | Card

Outstanding penalties: ₦0.00
==============================================================================
```

---

## Error Handling

The system raises clear exceptions for invalid operations.

| Situation | Exception |
|---|---|
| Premium or coverage amount is zero or negative | `ValueError` |
| Updating a field that is not allowed | `AttributeError` |
| Suspending, reactivating or updating a removed product | `ValueError` |
| Unknown product or policyholder ID | `KeyError` |
| Registering a duplicate email | `ValueError` |
| Suspending an already-suspended holder (or reactivating an active one) | `ValueError` |
| Suspended holder subscribing or paying | `PermissionError` |
| Subscribing to an inactive product, or to one already held | `ValueError` |
| Paying for a product the holder does not hold, or an inactive product | `ValueError` |
| Payment smaller than premium plus penalties (after credit) | `ValueError` |

---

## Design Notes

- **Separation of concerns:** products, policyholders and payments each live in their own module.
- **Manager classes:** `ProductCatalog`, `PolicyholderRegistry` and `PaymentManager` handle collections and business logic, keeping the entity classes simple.
- **Soft delete:** removed products stay in the catalog with status `removed`, preserving historical records.
- **Penalty once per due date:** `penalty_applied_for` ensures a missed due date is only penalised once, even if `apply_penalties()` runs repeatedly.
- **Configurable rules:** the grace period, penalty rate, reminder window and billing period are constructor arguments.
- **Date injection:** methods accept an `as_of` or `payment_date` argument, so scenarios can be simulated without waiting for real dates.
- **Currency:** amounts are shown in Nigerian Naira (₦).
