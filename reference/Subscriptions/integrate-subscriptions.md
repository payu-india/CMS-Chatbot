---
title: Integrate Subscriptions
excerpt: >-
  Path for a merchant developer to register a mandate, notify the customer,
  collect a recurring charge, and manage that mandate.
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
Use this page to integrate PayU Subscriptions with APIs. Each step links to the pages for that job. The endpoint page has the path, parameters, and hash for that call.

***

## Integrate

1. **Create a plan when the mandate uses one.** [Plans](https://docs.payu.in/reference/plans) covers create, get, list, update, and delete. Get a Public Subscription Plan returns the active plan and its active pricing. Skip this step when the mandate does not use a plan.
2. **Register the mandate.** [Register a Mandate](https://docs.payu.in/reference/register-mandate) covers PayU Hosted Checkout, merchant-hosted checkout, saved cards, and Cards SI Decoupled. For eNACH, use [eNACH](https://docs.payu.in/reference/enach) to look up the bank, start the mandate, and read it back.
3. **Notify before the debit when the instrument requires it.** [Notify and Charge](https://docs.payu.in/reference/notify-and-charge) has Pre-debit Notification for cards and UPI. An eNACH pre-debit returns that a notification is not required.
4. **Collect the recurring amount.** Use SI Transaction or Recurring Payment for cards, UPI, and net banking. For eNACH, register the payment and then read it back.
5. **Manage the mandate.** [Manage a Mandate](https://docs.payu.in/reference/manage-mandate) covers status, modify, revoke or cancel, the standing-instruction token, and issuer updates.
6. **Operate the merchant account when you need it.** [Merchant Operations](https://docs.payu.in/reference/merchant-operations) covers merchant config, card flags, retry settings, payment-gateway priority, invoice payment details, and plan audit. These calls are not required to take the first charge.

***

## Categories

<Cards>
  <Card title="Plans" href="https://docs.payu.in/reference/plans">
    Create and maintain the subscription plan.
  </Card>
  <Card title="Register a Mandate" href="https://docs.payu.in/reference/register-mandate">
    Collect consent on PayU Hosted Checkout, on your checkout, or with Cards SI Decoupled.
  </Card>
  <Card title="eNACH" href="https://docs.payu.in/reference/enach">
    Look up banks, start and read a mandate, register a debit, and maintain the eNACH merchant.
  </Card>
  <Card title="Notify and Charge" href="https://docs.payu.in/reference/notify-and-charge">
    Send the pre-debit notification, then collect the recurring amount.
  </Card>
  <Card title="Manage a Mandate" href="https://docs.payu.in/reference/manage-mandate">
    Check status, modify, revoke or cancel, update a token, and receive issuer updates.
  </Card>
  <Card title="Merchant Operations" href="https://docs.payu.in/reference/merchant-operations">
    Configure the merchant, flags, retry settings, and read invoice or audit details.
  </Card>
</Cards>
