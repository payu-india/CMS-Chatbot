---
title: Notify and Charge
excerpt: Send the pre-debit notification, then collect the recurring amount.
deprecated: false
hidden: false
metadata:
  robots: index
next:
  description: Explore related information and resources.
  pages:
    - slug: pre_debit_notification_api
      title: Pre-debit Notification API
      type: basic
    - slug: predebit
      title: Pre-debit Notification
      type: basic
    - slug: pre-debit-si-api-parallel-sequencing
      title: Pre-Debit SI API
      type: basic
    - slug: si-transaction-api-parallel-sequencing
      title: SI Transaction API
      type: basic
    - slug: recurring_payment_api
      title: Recurring Payment Transaction API
      type: basic
    - slug: subscriptions-pdn-rp
      title: PDN and Recurring
      type: basic
    - slug: subscriptions-pdn-rp-old
      title: PDN and Recurring (earlier)
      type: basic
---
Use Pre-debit Notification before a card or UPI debit. For eNACH, that call returns that a notification is not required. Collect the amount with SI Transaction or Recurring Payment. For an eNACH debit, use Register eNACH Payment.

The predebit page and the earlier PDN and recurring page stay in this section. Start with Pre-debit Notification, SI Transaction, and Recurring Payment.

***

## Endpoints

<Cards>
  <Card title="Pre-debit Notification" href="https://docs.payu.in/reference/pre_debit_notification_api">
    Notify the customer before a card or UPI debit.
  </Card>
  <Card title="Pre-debit Notification (hidden copy)" href="https://docs.payu.in/reference/predebit">
    Hidden page for the same pre-debit notification route.
  </Card>
  <Card title="Pre-Debit SI API" href="https://docs.payu.in/reference/pre-debit-si-api-parallel-sequencing">
    Pre-debit notification with parallel sequencing.
  </Card>
  <Card title="SI Transaction API" href="https://docs.payu.in/reference/si-transaction-api-parallel-sequencing">
    Collect a recurring charge, including UPI AutoPay parallel sequencing.
  </Card>
  <Card title="Recurring Payment Transaction API" href="https://docs.payu.in/reference/recurring_payment_api">
    Collect a recurring payment.
  </Card>
  <Card title="PDN and Recurring" href="https://docs.payu.in/reference/subscriptions-pdn-rp">
    Pre-debit and recurring charge together.
  </Card>
  <Card title="PDN and Recurring (earlier)" href="https://docs.payu.in/reference/subscriptions-pdn-rp-old">
    Earlier page for pre-debit and recurring charge.
  </Card>
</Cards>
