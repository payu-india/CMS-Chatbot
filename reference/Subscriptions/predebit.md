---
api:
  file: pre-debit-notification(13-10-2026).json
  operationId: predebit
hidden: true
link:
  new_tab: false
---
The **Pre-Debit Notification** API allows the merchants to send a pre-debit notification to the customer regarding an upcoming payment which will be deducted from the customer’s account as part of the registration. There is a mandate to send this notification to the customer at least 48 hours before the actual debit, that is, 48 hours before calling the Recurring API.

<KeyHashForGeneralParametersDescription />

<br />

<Callout icon="❗️" theme="error">
  ### Reminder

  * Check the mandate status before calling the **Pre-Debit Notification** API.
  * Unless the Pre-Debit notification API is implemented, the **Recurring Payment Transaction** API will not work, and you will not be able to charge the customer for the given billing cycle.
  * An eNACH mandate returns success with message `Not required for ENACH transactions`. A UPI mandate returns the forwarded response body unchanged.
</Callout>

### Environment

|                        |                                                                      |
| :--------------------- | :------------------------------------------------------------------- |
| Production Environment | `https://info.payu.in/subscription_service/v1/mandate/pre-debit-notification` |
| Test Environment       | `https://test.payu.in/subscription_service/v1/mandate/pre-debit-notification` |

<Accordion title="Sample request" icon="fa-upload">
  #### Cards

  ```curl
  curl --location 'https://test.payu.in/subscription_service/v1/mandate/pre-debit-notification' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'key=YOUR_KEY' \
  --data-urlencode 'command=pre_debit_SI' \
  --data-urlencode 'hash=YOUR_HASH' \
  --data-urlencode 'var1={"authPayuId":"403993715524262603","requestId":"REQ-2024-001","amount":"100.00","debitDate":"2026-03-20","invoiceDisplayNumber":"INV-12345","additional_charges":"CCSI:10,DCSI:20"}' 
  ```

  #### UPI

  ```curl
  curl --location 'https://test.payu.in/subscription_service/v1/mandate/pre-debit-notification' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'key=YOUR_KEY' \
  --data-urlencode 'command=pre_debit_SI' \
  --data-urlencode 'hash=YOUR_HASH' \
  --data-urlencode 'var1={"authPayuId":"25600438037","requestId":"REQ-2024-001-SEQ2","amount":"100.00","debitDate":"2026-03-20","invoiceDisplayNumber":"INV-12345","mandateSeqNo":"2"}'
  ```
</Accordion>

<Accordion title="Sample response" icon="fa-download">
  **Successful sceanario**

  #### Cards

  ```json
  {
    "invoiceid": "76323425",
    "approvedStatus": "na",
    "invoiceStatus": "unpaid",
    "amount": "100.00",
    "status": 1,
    "message": "Invoice Created Successfully",
    "action": "MANDATE_PRE_DEBIT"
  }
  ```

  #### eNACH

  ```json
  {
    "status": 1,
    "message": "Not required for ENACH transactions",
    "action": "MANDATE_PRE_DEBIT"
  }
  ```

  #### UPI

  ```json
  {
      "status": 1,
      "action": "MANDATE_PRE_DEBIT",
      "message": "Request Processed Successfully"
  }
  ```

  **Failure Scenarios**

  *  Mandate is active in PayU DB and Pre-Debit gets declined from Bank/NPCI

  ```json
  {
  "status":  “QC”   ----- >> Bank/NPCI Error Code
  "action": "MANDATE_PRE_DEBIT",
  "message": “MANDATE HAS BEEN REVOKED”. ---- >> Description against error code
  }
  ```

  Where, the **message** parameter in the response will display error code according to the scenario

  * Mandate is already Paused/ Revoked in PayU DB

  ```json
  {
  "status": 0,
  "action": "MANDATE_PRE_DEBIT",
  "message": "Consent is Not Enrolled Or Not IN Active State"
  }
  ```

  Where, the **message** parameter in the response will display according to the scenario.
</Accordion>

<Accordion title="Response parameters" icon="fa-download">
  | Parameter Name                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                      |
  | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | status                               | Status defines acknowledgment from PayU. Possible values are :<br />· **1**- This value indicates that pre-debit notification is triggered successfully for customer or deleted successfully in case of action delete.<br /><br />· **0** – This value indicates pre-debit notification failed to get triggered and merchant should retry after some time to trigger the same or failed to get deleted in case of action delete. |
  | action                               | Always returned as "MANDATE_PRE_DEBIT" to highlight the type of action.                                                                                                                                                                                                                                                                                                                                                          |
  | message                              | Description of the pre-debit notification process                                                                                                                                                                                                                                                                                                                                                                                |
  | invoiceId<br />`only for cards`      | This is an acknowledgment ID that a pre debit notification has been sent for processing.                                                                                                                                                                                                                                                                                                                                         |
  | amount                               | The transaction amount for which the pre-debit notification has been sent.                                                                                                                                                                                                                                                                                                                                                       |
  | invoiceStatus<br />`only for cards`  | This is the status of the invoice whether it has been charged for recurring or not. Values can be:<br />\- Paid<br />\- Unpaid<br />\- Deleted<br />Since these statuses come from a third-party vendor, so these can vary if there is an addition of new status at the vendor end                                                                                                                                               |
  | approvedStatus<br />`only for cards` | This is for cases where the transaction is above 15000 as RBI guideline says approval is required through AFA (Additional Factor authentication). Values can be:<br />\- Pending<br />\- Approved<br />\- Not_applicable<br />Since these statuses come from third-party vendors, so these can vary if there is an addition of new status at the vendor end.                                                                     |

  **var1 JSON fields description**

  The **var1** variable is in JSON format and comprises of the following parameters:

  | JSON Field                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
  | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | authpayuid<br />`mandatory`                                 | The value of mihpayid returned in the payment response of Registration transaction when transaction is successfully completed. You need to map this value against the customer profile so that the correct authPayuid is passed in the request.                                                                                                                                                                                                                                                                      |
  | requestId<br />`mandatory`                                  | Unique request value generated at merchant's end to distinguish independent request calls.                                                                                                                                                                                                                                                                                                                                                                                                                           |
  | debitDate<br />`mandatory for cards and UPI`                | The date of debit when the recurring charge will be applied.<br />**In UPI:** For all frequencies (other than Daily and Adhoc), the merchant must send the notification 48 hours before the debit. For Daily and Adhoc frequency, the merchant must send the notification 24 hours before the debit. If the notification is sent after these durations, the debit will fail.                                                                                                                                         |
  | invoiceDisplayNumber<br />`mandatory only for cards`        | A unique display number by merchant for every subsequent invoice/recurring charge. This can be displayed on the merchant's panel to the customer. This same value needs to be sent in the Recurring Payment API as well.                                                                                                                                                                                                                                                                                             |
  | amount<br />`mandatory for cards and UPI`                   | The transaction amount which will be deducted from the customer's payment instrument.<br />**For Cards:** In case of a Fixed billing plan, this amount should be the same as the `billingAmount` sent during the Registration transaction. In case of an Adhoc billing plan, this amount should be equal to or lesser than the `billingAmount` sent during Registration.<br />**Note:** For UPI, the amount must match the next execution amount exactly — otherwise the next recurring execution request will fail. |
  | action<br />`optional`                                      | `create`, `retrieve`, or `delete`. Matching is case-insensitive. A blank action defaults to `create`. `retrieve` and `delete` still require `authPayuId`, `requestId`, and, for cards, `invoiceDisplayNumber`.                                                                                                                                                                                                                                                                                             |
  | additional_charges<br />`optional` {/* [NEW] */}            | Flat convenience fee per SI card type, expressed as a comma-separated string of `IBIBOCODE:value` pairs (e.g., `CCSI:10,DCSI:20,AMEXSI:30,HDFCDCSI:40`). Applicable only for Cards SI mandates when the `enableSIPredebitConvFee` and `enableCardsSiDynamicConv` flags are active on the MID.<br />Allowed ibibocodes: **CCSI** (Credit Card SI), **DCSI** (Debit Card SI), **AMEXSI** (American Express SI), **HDFCDCSI** (HDFC Debit Card SI), **VISASI** (Visa SI).                                               |
  | percentage_additional_charges<br />`optional` {/* [NEW] */} | Percentage-based convenience fee per SI card type, expressed as a comma-separated string of `IBIBOCODE:value` pairs (e.g., `CCSI:100,DCSI:90,AMEXSI:80,HDFCDCSI:70`). Uses the same ibibocodes as `additional_charges`. Applicable only when `enableSIPredebitConvFee` and `enableCardsSiDynamicConv` flags are active on the MID.                                                                                                                                                                                   |
</Accordion>

## UPI Sequencing

You may attempt multiple pre-debits and executions simultaneously in certain scenarios. To address such scenarios, **mandateSeqNo** field in var1 parameter in the **Pre Debit Notification** API. This is applicable only for UPI autopay transactions.
A sequence is posted based on Mandate creation. When consent is taken, the first execution is carried out in real-time, and the execution sequence is set to 1. The subsequent pre-debit will start from 2.

<Accordion title="Sample request" icon="fa-code">
  ```curl
  curl --location 'https://test.payu.in/subscription_service/v1/mandate/pre-debit-notification' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'key=YOUR_KEY' \
  --data-urlencode 'command=pre_debit_SI' \
  --data-urlencode 'var1={"authPayuId":"25600438037","requestId":"REQ-2024-001-SEQ2","debitDate":"2026-03-20","amount":"100.00","invoiceDisplayNumber":"INV-12345","mandateSeqNo":"2"}' \
  --data-urlencode 'hash=YOUR_HASH'
  ```
</Accordion>

## Error Codes

<Callout icon="📘" theme="info">
  **Status:** It defines acknowledgment from PayU. Possible values are :

  * **1**- This value indicates that pre-debit notification is triggered successfully for customer or deleted successfully in case of action delete.
  * **0** – This value indicates pre-debit notification failed to get triggered and merchant should retry after some time to trigger the same or failed to get deleted in case of action delete.
</Callout>

<Accordion title="Response in various scenarios" icon="fa-code">
  | Scenario                 | Response Payload                                                                                                                       |
  | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
  | **Success Cases**        |                                                                                                                                        |
  | Successful Pre-debit     | `{"status":1,"action":"MANDATE_PRE_DEBIT","message":"Request Processed Successfully"}`                                                 |
  | _Failure Scenarios_\*    |                                                                                                                                        |
  | Invalid mandateSeqNo     | `{"status":0,"message":"Invalid value for mandateSeqNo","action":"MANDATE_PRE_DEBIT"}`                                                 |
  | Duplicate Pre-debit      | `{"status":"E9254","action":"MANDATE_PRE_DEBIT","message":"Predebit notification already sent for the mandate sequence no.:2"}`        |
  | Execution Already Exists | `{"status":"E9256","action":"MANDATE_PRE_DEBIT","message":"Execution already sent for the mandate sequence no.:2"}`                    |
  | Too Far in Advance       | `{"status":"E9260","action":"MANDATE_PRE_DEBIT","message":"Predebit notification can only be sent for a maximum 30 days in advance."}` |
  | Incorrect Time Period    | `{"status":"E9263","action":"MANDATE_PRE_DEBIT","message":"Predebit for calculated sequence sent during incorrect period"}`            |
  | Mandate Revoked          | `{"status":"QC","action":"MANDATE_PRE_DEBIT","message":"MANDATE HAS BEEN REVOKED"}`                                                    |
  | Mandate Not Active       | `{"status":0,"action":"MANDATE_PRE_DEBIT","message":"Mandate is not active"}`                                                          |
</Accordion>

## Request parameters

<Accordion title="Reference information" icon="fa-book">
  <KeyHashForGeneralParametersDescription />
</Accordion>

Use the following sample values while trying out the API:

**Example values for fields in var1**:

* `authPayuId`: `10731087875`
* `requestId`: `23123abut12123osd14`
* `debitDate`: `2020-03-20`
* `amount`: `100.00`