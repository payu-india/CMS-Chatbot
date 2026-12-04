---
title: Register eNACH Payment
excerpt: Register a debit against an eNACH mandate. A successful debit returns status SUCCESS and status code 0.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to register an eNACH payment. A successful payment returns notification type PAYMENT_COMPLETION, status SUCCESS, and status code 0.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/payment
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/payment` |
| Production Environment | `https://info.payu.in/subscription_service/enach/payment` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/enach/payment" \
      -H "Content-Type: application/json" \
      -d '{
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            String body = """
    {
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/payment"))
                .method("POST", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/enach/payment"
    headers = {
        "Content-Type": "application/json"
    }
    payload = '''{
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/payment",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => '{
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    }',
      CURLOPT_HTTPHEADER => [
        "Content-Type: application/json"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/enach/payment", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/enach/payment");

    request.Content = new StringContent("""{
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/payment")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request.body = %q({
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "client_req_1001",
      "umrn": "YOUR_UMRN",
      "amount": 499.0,
      "currency": "INR",
      "notifyUrl": "https://example.com/notify"
    })
    response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: uri.scheme == "https") do |http|
      http.request(request)
    end
    puts response.body
    ```
  </Tab>

  <Tab title="Parameters and Description">
    <Callout icon="fad fa-table" theme="success">
      ### **Mandatory Parameters**

      Parameters marked with <RequiredStar /> are mandatory.
    </Callout>

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | <RequiredStar param="merchantAccessKey" /> | `string` Merchant access key. |
    | <RequiredStar param="clientRequestId" /> | `string` Client reference for this debit. |
    | <RequiredStar param="umrn" /> | `string` UMRN of the mandate. |
    | <RequiredStar param="amount" /> | `decimal` Debit amount. |
    | <RequiredStar param="notifyUrl" /> | `string` URL that receives the payment update. |
    | `source` | `string` Optional source. |
    | `currency` | `string` Currency code. |
    | `recurringPGId` | `string` Recurring payment gateway identifier. |
    | `hash` | `string` Optional request hash. This request class does not define the hash string. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "notificationType": "PAYMENT_COMPLETION",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "clientRequestId": "403993715524262603",
      "umrn": "YOUR_UMRN",
      "enachReferenceNumber": "ENACH1001",
      "currency": "INR",
      "amount": "499.00",
      "status": "SUCCESS",
      "statusCode": "0",
      "respMessage": "",
      "processor": "",
      "mandateRequestId": "",
      "createdDate": "",
      "modifiedDate": ""
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `notificationType` | Legacy notification type. A successful payment returns `PAYMENT_COMPLETION`. |
    | `merchantAccessKey` | Merchant access key. |
    | `clientRequestId` | PayU identifier of the payment, as a string. |
    | `umrn` | UMRN of the mandate. |
    | `enachReferenceNumber` | eNACH reference of the payment. |
    | `bankReferenceNumber` | Bank reference, when set. |
    | `currency` | Currency code. |
    | `amount` | Debit amount. |
    | `hash` | HMAC-SHA512 hex of `amount&&currency&&merchantAccessKey&&clientRequestId&&status&&enachReferenceNumber`, signed with the merchant secret. |
    | `status` | Legacy payment status. A successful payment returns `SUCCESS`. |
    | `statusCode` | Legacy status code. A successful payment returns `0`. |
    | `respMessage` | Status message. Empty when the payment has no status message. |
    | `processor` | Processor name. Empty when the payment has no processor. |
    | `mandateRequestId` | Returned as an empty string by this builder. |
    | `accountNumber` | Customer account number stored on the payment. |
    | `ifscCode` | Customer bank IFSC stored on the payment. |
    | `createdDate` | Returned as an empty string by this builder. |
    | `modifiedDate` | Returned as an empty string by this builder. |
    | `bankProcessedDate` | Bank processed time, when set. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Error while creating hash. Please inquire for the transaction" icon="fa-bug">
  ```json Error Response
  {
    "status": "INITIATED",
    "statusCode": "2",
    "respMessage": "Error while creating hash. Please inquire for the transaction"
  }
  ```

  **Reason:** This response is returned when the merchant has a secret and the response hash cannot be built.

  **Recommended Fix:** Inquire on the payment with Get eNACH Payment.
</Accordion>
