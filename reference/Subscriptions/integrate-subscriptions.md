---
title: Integrate Subscriptions
excerpt: >-
  Follow this order to take a recurring payment: create the plan (optional),
  register the mandate, notify the customer, collect the debit, and manage the
  mandate.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
next:
  description: Explore related information and resources.
  pages:
    - slug: plans
      title: Plans
      type: basic
    - slug: register-mandate
      title: Register a Mandate
      type: basic
    - slug: enach
      title: eNACH
      type: basic
    - slug: notify-and-charge
      title: Notify and Charge
      type: basic
    - slug: manage-mandate
      title: Manage a Mandate
      type: basic
    - slug: merchant-operations
      title: Merchant Operations
      type: basic
---
# Subscriptions API Overview

PayU subscriptions work through a mandate — a standing instruction the customer approves once at checkout. That approval returns a `mihpayid`, which you store as `authpayuid`. Every subsequent API call in this flow — notify, charge, modify, cancel — references that same `authpayuid`.

The only variation across payment methods is the pre-debit step: cards and UPI require a notification 24–36 hours before each debit. Net banking and eNACH skip it entirely.

> **If you are using a plan:** Plans are created from the PayU Dashboard. If your subscription is tied to a plan, pass the `planId` in the consent transaction in Step 1.

***

## API Flow

### 1. Register the mandate

POST to `_payment` with `si=1` and a `si_details` JSON that describes the billing terms. The customer completes a one-time payment or approval at checkout. On success, PayU returns a `mihpayid` — the mandate identifier. Store it as `authpayuid`. You will pass it to every subsequent API in this flow.

The consent experience differs by payment method: cards redirect to the card network's authentication page, UPI goes through the customer's UPI app, and net banking or eNACH sends the customer to their bank's portal.

For eNACH specifically, before initiating the mandate call the Get eNACH Supported Banks API to confirm which banks and verification modes — net banking, debit card, Aadhaar — are enabled on your account.

→ [Register a Mandate](https://docs.payu.in/reference/register-mandate)<br />→ [eNACH Supported Banks](https://docs.payu.in/reference/enach)

***

### 2. Send a pre-debit notification — cards and UPI only

At least 24–36 hours before the billing date, call `pre_debit_SI` with the `authpayuid`, the charge amount, and the debit date. PayU notifies the customer via SMS and email. This step is mandatory under RBI guidelines and must complete before you can call the charge API for that cycle.

Net banking and eNACH mandates skip this step entirely.

→ [Pre-Debit Notification](https://docs.payu.in/reference/pre-debit-notification)

***

### 3. Charge the mandate

Before each charge, verify the mandate is still active using the status API for that payment method: `check_mandate` for cards, `upi_mandate_status` for UPI, or `netbanking_mandate_status` for net banking and eNACH. Then call `si_transaction` server-to-server on the billing date. No customer interaction is needed.

→ [Recurring Payment](https://docs.payu.in/reference/recurring-payment)

***

### 4. Manage the mandate

Three things happen during the mandate lifecycle.

**Customer cancels** — call `mandate_revoke` for cards, `upi_mandate_revoke` for UPI, or the net banking cancel API before the next billing cycle. A cancelled mandate cannot be restored; the customer must register a new one from checkout.

**Issuer bank pushes a change** — card networks and banks can modify or cancel a mandate on their end. Set up the issuer bank webhook once so your system receives and processes those events.

**You need to modify the terms** — you can update the charge amount or frequency for Visa, Mastercard, and UPI mandates via their respective modify APIs. AMEX and net banking mandates do not support modification; cancel and re-register instead.

→ [Manage a Mandate](https://docs.payu.in/reference/manage-mandate)

***

## Flow by payment method

| Step                                    | Cards                  | UPI              | Net Banking | eNACH         |
| --------------------------------------- | ---------------------- | ---------------- | ----------- | ------------- |
| Check supported banks                   | —                      | —                | —           | Before Step 1 |
| Register mandate (`_payment`, `si=1`)   | ✓                      | ✓                | ✓           | ✓             |
| Pre-Debit Notification (`pre_debit_SI`) | 24–36 hrs before       | 24–36 hrs before | —           | —             |
| Charge (`si_transaction`)               | ✓                      | ✓                | ✓           | ✓             |
| Modify mandate                          | Visa / Mastercard only | ✓                | —           | —             |
| Cancel mandate                          | ✓                      | ✓                | ✓           | ✓             |

***

## Where to go next

<Cards>
  <Card title="Register a Mandate" href="https://docs.payu.in/reference/register-mandate">
    Collect the customer's consent and receive the authpayuid.
  </Card>

  <Card title="eNACH" href="https://docs.payu.in/reference/enach">
    Fetch supported banks and verification modes before starting an eNACH mandate.
  </Card>

  <Card title="Pre-Debit Notification" href="https://docs.payu.in/reference/pre-debit-notification">
    Notify the customer 24–36 hours before a card or UPI debit.
  </Card>

  <Card title="Recurring Payment" href="https://docs.payu.in/reference/recurring-payment">
    Charge the approved mandate on the billing date.
  </Card>

  <Card title="Manage a Mandate" href="https://docs.payu.in/reference/manage-mandate">
    Check status, modify the terms, cancel, or handle issuer bank events.
  </Card>
</Cards>
