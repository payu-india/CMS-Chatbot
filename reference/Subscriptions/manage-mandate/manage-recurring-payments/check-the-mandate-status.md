---
title: Check the Mandate Status
excerpt: >-
  Check mandate status for recurring payments across cards, NetBanking, and UPI.
  Retrieve updates on mandate validity, lifecycle, and transaction eligibility
  using PayU APIs.
deprecated: false
hidden: true
metadata:
  robots: index
updatedAt: 2026-12-02T14:15:00.000Z
---
Use this endpoint to check the mandate status of the following payment methods:

- Cards
- NetBanking
- UPI

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /merchant/postservice.php
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                                      |
| :--------------------- | :----------------------------------------------------------- |
| Test Environment       | `https://test.payu.in/merchant/postservice.php?form=2`       |
| Production Environment | `https://info.payu.in/merchant/postservice.php?form=2`       |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/merchant/postservice.php?form=2" \
    --form "form=2" \
    --form "key=smsplus" \
    --form "command=check_mandate_status" \
    --form 'var1={"authPayuId":"25599222315","requestId":"403993715532527858","endDate":"2025-11-15","amount":"1"}' \
    --form "hash=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    ```
    ```java
    import java.net.URI;
    import java.net.URLEncoder;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.nio.charset.StandardCharsets;
    import java.util.LinkedHashMap;
    import java.util.Map;
    import java.util.stream.Collectors;

    public class CheckMandateStatus {
        public static void main(String[] args) throws Exception {
            Map<String, String> form = new LinkedHashMap<>();
            form.put("form", "2");
            form.put("key", "smsplus");
            form.put("command", "check_mandate_status");
            form.put("var1", "{\"authPayuId\":\"25599222315\",\"requestId\":\"403993715532527858\",\"endDate\":\"2025-11-15\",\"amount\":\"1\"}");
            form.put("hash", "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef");
            String body = form.entrySet().stream()
                .map(entry -> URLEncoder.encode(entry.getKey(), StandardCharsets.UTF_8) + "=" + URLEncoder.encode(entry.getValue(), StandardCharsets.UTF_8))
                .collect(Collectors.joining("&"));
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/merchant/postservice.php?form=2"))
                .header("Content-Type", "application/x-www-form-urlencoded")
                .POST(HttpRequest.BodyPublishers.ofString(body))
                .build();
            System.out.println(HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString()).body());
        }
    }
    ```
    ```python
    import requests

    response = requests.post(
        "https://test.payu.in/merchant/postservice.php?form=2",
        data={
            "form": "2",
            "key": "smsplus",
            "command": "check_mandate_status",
            "var1": '{"authPayuId":"25599222315","requestId":"403993715532527858","endDate":"2025-11-15","amount":"1"}',
            "hash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
        },
    )
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/merchant/postservice.php?form=2",
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => [
            "form" => "2",
            "key" => "smsplus",
            "command" => "check_mandate_status",
            "var1" => '{"authPayuId":"25599222315","requestId":"403993715532527858","endDate":"2025-11-15","amount":"1"}',
            "hash" => "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
        ],
        CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const body = new URLSearchParams({
      form: "2",
      key: "smsplus",
      command: "check_mandate_status",
      var1: '{"authPayuId":"25599222315","requestId":"403993715532527858","endDate":"2025-11-15","amount":"1"}',
      hash: "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    });
    const response = await fetch("https://test.payu.in/merchant/postservice.php?form=2", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var form = new FormUrlEncodedContent(new Dictionary<string, string>
    {
        ["form"] = "2",
        ["key"] = "smsplus",
        ["command"] = "check_mandate_status",
        ["var1"] = "{\"authPayuId\":\"25599222315\",\"requestId\":\"403993715532527858\",\"endDate\":\"2025-11-15\",\"amount\":\"1\"}",
        ["hash"] = "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    });
    var response = await client.PostAsync("https://test.payu.in/merchant/postservice.php?form=2", form);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/merchant/postservice.php?form=2")
    request = Net::HTTP::Post.new(uri)
    request.set_form_data({
      "form" => "2",
      "key" => "smsplus",
      "command" => "check_mandate_status",
      "var1" => '{"authPayuId":"25599222315","requestId":"403993715532527858","endDate":"2025-11-15","amount":"1"}',
      "hash" => "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    })
    response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) { |http| http.request(request) }
    puts response.body
    ```
  </Tab>

  <Tab title="Parameters and Description">
    <Callout icon="fad fa-table" theme="success">
      ### **Mandatory Parameters**

      Parameters marked with <RequiredStar /> are mandatory.
    </Callout>

    | **Parameter**                    | **Description**                                                                                                                                                                                                                                     |
| :------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <RequiredStar param="key" />     | `varchar` The unique Merchant Key provided by PayU for your account.                                                                                                                                                                                |
| <RequiredStar param="command" /> | `varchar` The command API follows. Possible values: <ul><li>**For Cards:** <code>check\_mandate\_status</code></li> <li>**For NetBanking (NB):** <code>NB\_mandate\_status</code></li> <li>**For UPI:** <code>upi\_mandate\_status</code></li></ul> |
| `var1`                           | `JSON` The variable details. Parameter description are explained in the [`var1` Object Parameters](https://docs.payu.in/reference/check-the-mandate-status#var1-object-parameters) section.                                                         |
| <RequiredStar param="hash" />    | `varchar` 512 SHA hash strings generated by encrypting request parameters so that any tampering can be avoided. The value is calculated using the following logic: `hash = sha512(key\|command\|var1\|SALT)`                                        |

    ### `var1` Object

| **Parameter**                       | **Description**                                                                                                                                                                                                                                                                                                     |
| :---------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <RequiredStar param="authPayuId" /> | `string` The value of `mihpayid` is returned in the payment response of the Registration transaction when the transaction is successfully completed. As described earlier, the merchant needs to map this value against the customer profile at his end so that correct `authPayuid` will be passed in the request. |
| <RequiredStar param="requestId" />  | `string` A unique request value generated at merchant’s end to distinguish independent request call.                                                                                                                                                                                                                |
| `endDate`                           | `date` The end date of the mandate. For example, `2025-11-15`.                                                                                                                                                                                                                                                      |
| `amount`                            | `integer` The mandate amount in INR. For example, `1`.                                                                                                                                                                                                                                                              |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Cards - Success Response
    {
      "status": "active",
      "action": "check_mandate_status",
      "authpayuid": 25599222315,
      "amount": "1",
      "mandateStartDate": "2025-10-14",
      "mandateEndDate": "2027-12-01"
    }
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter**      | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `status`           | The mandate status. Possible values: <ul><li>**For Cards**: <code>active</code>, <code>cancelled</code>, <code>discarded, deleted</code>, <code>failed</code>, <code>expired</code>, and <code>paused</code></li> <li>**For NetBanking**: <code>INITIATED</code>, <code>SUCCESS</code>, <code>FAILED</code>, <code>CANCEL\_INITIATED</code>, <code>CANCEL\_PENDING</code>, <code>CANCEL\_SUCCESS</code>, <code>CANCEL\_FAILED</code>, and <code>CANCEL\_INITIATION\_FAILED</code></li> <li>**For UPI**: <code>active</code>, <code>cancelled</code>, <code>discarded, deleted</code>, <code>failed</code>, <code>expired</code>, and <code>paused</code></li></ul> |
| `action`           | The command echoed in the response. Possible values: <ul><li>**For Cards:** <code>check_mandate_status</code></li> <li>**For NetBanking**: <code>NB_mandate_status</code></li> <li>**For UPI** <code>MANDATE_STATUS</code></li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `authpayuid`       | The value of registration transaction ID sent in the request.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `amount`           | The billing amount as sent in the request.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `mandateStartDate` | The mandate start date as sent in the request.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `mandateEndDate`   | The mandate end date as sent in the request.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios divided as per payment methods.

### Cards

Below are the errors associated to cards.

<Accordion title="Cancelled" icon="fa-bug">
  ```json Error Response
  {
    "status": "cancelled",
    "action": "check_mandate_status",
    "authpayuid": "19122384119",
    "amount": 18029,
    "mandateStartDate": "2024-02-06",
    "mandateEndDate": "2030-02-06"
  }
  ```

  **Reason:** This error occurs when you try to check the status of a cancelled mandate.

  **Recommended Fix:** Register a new mandate before checking status again.
</Accordion>

<Accordion title="SI is not valid" icon="fa-bug">
  ```json Error Response
  {
    "status": 422,
    "errorCode": "ER0816",
    "errorMessage": "SI is not valid",
    "action": "check_mandate_status"
  }
  ```

  **Reason:** This error occurs when the SI instructions of a mandate is invalid.

  **Recommended Fix:** Confirm the mandate registration succeeded, then retry with that `authPayuId`.
</Accordion>

<Accordion title="Discarded" icon="fa-bug">
  ```json Error Response
  {
    "status": "discarded",
    "action": "check_mandate_status",
    "authpayuid": "16696314880",
    "amount": 599,
    "mandateStartDate": "2024-01-30",
    "mandateEndDate": "2029-01-30"
  }
  ```

  **Reason:** This error occurs when you try to check the status of a discarded mandate.

  **Recommended Fix:** Use the `authPayuId` of a mandate that was not discarded.
</Accordion>

<Accordion title="Consent is not mandated" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Consent is Not Mandated",
    "action": "check_mandate_status"
  }
  ```

  **Reason:** This error occurs when the consent is not mandated.

  **Recommended Fix:** Complete the consent transaction for this registration, then retry.
</Accordion>

<Accordion title="Failed" icon="fa-bug">
  ```json Error Response
  {
    "status": "failed",
    "action": "check_mandate_status",
    "authpayuid": "15598035386",
    "amount": 149,
    "mandateStartDate": "2022-08-30",
    "mandateEndDate": "2027-08-30"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a failed mandate.

  **Recommended Fix:** Register the mandate again and use the new `authPayuId`.
</Accordion>

<Accordion title="Deleted" icon="fa-bug">
  ```json Error Response
  {
    "status": "deleted",
    "action": "check_mandate_status",
    "authpayuid": "21830274499",
    "amount": 23888,
    "mandateStartDate": "2025-02-07",
    "mandateEndDate": "2026-01-07",
    "deletedon": "2025-01-26T01:00:33+05:30"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a deleted mandate.

  **Recommended Fix:** Use the `authPayuId` of a mandate that is still active.
</Accordion>

<Accordion title="Expired" icon="fa-bug">
  ```json Error Response
  {
    "status": "expired",
    "action": "check_mandate_status",
    "authpayuid": "20962358568",
    "amount": 63000,
    "mandateStartDate": "2024-11-07",
    "mandateEndDate": "2025-01-07"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a expired mandate.

  **Recommended Fix:** Register a new mandate if the previous end date has passed.
</Accordion>

<Accordion title="authPayuId is mandatory" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "authPayuId is mandatory",
    "action": "check_mandate_status"
  }
  ```

  **Reason:** This error occurs when you do not pass the `authPayuId` parameter.

  **Recommended Fix:** Include `authPayuId` in `var1` and retry.
</Accordion>

<Accordion title="INTERNAL_ERROR" icon="fa-bug">
  ```json Error Response
  {
    "status": 422,
    "errorCode": "ER1002",
    "errorMessage": "INTERNAL_ERROR",
    "action": "check_mandate_status"
  }
  ```

  **Reason:** This error occurs when there is an internal error while polling the API .

  **Recommended Fix:** Retry the request.
</Accordion>

<Accordion title="Paused" icon="fa-bug">
  ```json Error Response
  {
    "status": "paused",
    "action": "check_mandate_status",
    "authpayuid": 21652087097,
    "amount": "5",
    "mandateStartDate": "2024-11-24",
    "mandateEndDate": "2025-12-07"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a paused mandate.

  **Recommended Fix:** Resume the mandate, or check a mandate that is not paused.
</Accordion>

### NetBanking

Below are the errors associated to NetBanking.

<Accordion title="ENACH Mandate entry not found" icon="fa-bug">
  ```json Error Response
  {
      "status": 0,
      "message": "ENACH Mandate entry not found",
      "action": "NB_mandate_status"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a unregistered ENACH mandate.

  **Recommended Fix:** Send the `authPayuId` from a completed NetBanking registration.
</Accordion>

### UPI

Below are the errors associated to UPI.

<Accordion title="Mandate entry not found" icon="fa-bug">
  ```json Error Response
  {
      "status": 0,
      "message": "Mandate entry not found",
      "action": "MANDATE_STATUS"
  }
  ```

  **Reason:** This error occurs when you try to access the details of a unregistered mandate.

  **Recommended Fix:** Send the `authPayuId` from a completed UPI registration.
</Accordion>

