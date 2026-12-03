---
title: Integrate Subscriptions
excerpt: >-
  Follow this order to take a recurring payment: create the plan, register the
  mandate, notify the customer, collect the debit, and manage the mandate.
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
A customer approves a mandate once. On each billing date you notify them when the payment method requires it, collect the amount, and keep that mandate current for as long as the subscription runs. Call the steps in this order. Each endpoint page has the path, parameters, and hash for that call.

***

## Integrate Subscriptions

1. **Create the plan.** A gym defines one monthly membership and then signs every new member up to that same plan. Go to [Plans](https://docs.payu.in/reference/plans). When the subscription has no plan, go straight to the next step.
2. **Register the mandate.** During checkout the customer approves a standing instruction on a card, UPI, net banking, or eNACH account, so later debits do not need another payment page. Go to [Register a Mandate](https://docs.payu.in/reference/register-mandate). For eNACH, confirm the bank and start the mandate on [eNACH](https://docs.payu.in/reference/enach).
3. **Tell the customer about the upcoming debit.** Before a card or UPI debit, the customer receives the amount and the date. An eNACH debit continues without that notice. Go to [Notify and Charge](https://docs.payu.in/reference/notify-and-charge).
4. **Collect the amount.** On the billing date, charge the approved mandate for that cycle. For eNACH, register the payment and then read it back. Stay on [Notify and Charge](https://docs.payu.in/reference/notify-and-charge) for cards, UPI, and net banking, and return to [eNACH](https://docs.payu.in/reference/enach) for an eNACH debit.
5. **Keep the mandate current.** A customer asks to stop, so you revoke the mandate before the next cycle. You can also check that it is still active, or receive a cancellation from the issuer bank. Go to [Manage a Mandate](https://docs.payu.in/reference/manage-mandate).
6. **Set the account up around this flow.** A failed debit should retry on your schedule, and a customer asking about a charge should lead you to that invoice. Go to [Merchant Operations](https://docs.payu.in/reference/merchant-operations).

***

## Where to go next

<Cards>
  <Card title="Plans" href="https://docs.payu.in/reference/plans">
    Create the plan your customers will subscribe to.
  </Card>
  <Card title="Register a Mandate" href="https://docs.payu.in/reference/register-mandate">
    Have the customer approve the standing instruction at checkout.
  </Card>
  <Card title="eNACH" href="https://docs.payu.in/reference/enach">
    Send the customer to their bank to approve an eNACH mandate, then debit it.
  </Card>
  <Card title="Notify and Charge" href="https://docs.payu.in/reference/notify-and-charge">
    Tell the customer about the debit, then collect it.
  </Card>
  <Card title="Manage a Mandate" href="https://docs.payu.in/reference/manage-mandate">
    Check the mandate, change it, or stop it.
  </Card>
  <Card title="Merchant Operations" href="https://docs.payu.in/reference/merchant-operations">
    Retry a failed debit, or look up the invoice a customer is asking about.
  </Card>
</Cards>
