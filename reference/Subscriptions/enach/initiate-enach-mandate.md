---
title: Initiate eNACH Mandate
excerpt: Start an eNACH mandate and receive the status code and response message for the created request.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to initiate an eNACH mandate. A successful initiation returns HTTP 200 with status code 200 and response message SUCCESS.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/mandate/initiate
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/mandate/initiate` |
| Production Environment | `https://info.payu.in/subscription_service/enach/mandate/initiate` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/enach/mandate/initiate" \
      -H "Content-Type: application/json" \
      -d '{
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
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
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/mandate/initiate"))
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

    url = "https://test.payu.in/subscription_service/enach/mandate/initiate"
    headers = {
        "Content-Type": "application/json"
    }
    payload = '''{
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/mandate/initiate",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => '{
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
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
    const response = await fetch("https://test.payu.in/subscription_service/enach/mandate/initiate", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/enach/mandate/initiate");

    request.Content = new StringContent("""{
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/mandate/initiate")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request.body = %q({
      "merchantRequestId": "mer_req_1001",
      "clientRequestId": "client_req_1001",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "returnUrl": "https://example.com/return",
      "billingCycle": "MONTHLY",
      "paymentStartDate": "2026-12-20",
      "amount": "499.00",
      "currency": "INR",
      "setupAmount": "499.00",
      "setupCurrency": "INR",
      "customerName": "Test Customer",
      "customerAccountNo": "YOUR_ACCOUNT_NUMBER",
      "customerAccountType": "SAVINGS",
      "bankCode": "TEST",
      "pgParams": {
        "pgCode": "NPCI"
      }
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
    | <RequiredStar param="merchantRequestId" /> | `string` Merchant reference for this mandate. |
    | <RequiredStar param="clientRequestId" /> | `string` Client reference for this mandate. |
    | <RequiredStar param="merchantAccessKey" /> | `string` Merchant access key. |
    | <RequiredStar param="returnUrl" /> | `string` URL the bank returns the customer to. |
    | `notifyUrl` | `string` Optional notification URL. |
    | `cancelnotifyUrl` | `string` Optional cancellation notification URL. |
    | <RequiredStar param="billingCycle" /> | `string` Billing cycle. Possible values: <ul><li><code>ADHOC</code></li><li><code>DAILY</code></li><li><code>WEEKLY</code></li><li><code>MONTHLY</code></li><li><code>YEARLY</code></li><li><code>ONCE</code></li></ul> |
    | `billingInterval` | `string` Number of billing periods between charges. |
    | <RequiredStar param="paymentStartDate" /> | `string` Mandate start date. Must be a future date. |
    | `paymentEndDate` | `string` Mandate end date. |
    | <RequiredStar param="amount" /> | `string` Numeric amount. |
    | <RequiredStar param="currency" /> | `string` Currency code. |
    | <RequiredStar param="setupAmount" /> | `string` Numeric setup amount. |
    | <RequiredStar param="setupCurrency" /> | `string` Setup currency code. |
    | <RequiredStar param="customerName" /> | `string` Customer name, up to 100 characters. |
    | <RequiredStar param="customerAccountNo" /> | `string` Customer account number. |
    | <RequiredStar param="customerAccountType" /> | `string` Account type, such as savings. |
    | `customerMobNo` | `string` Customer mobile number. |
    | `customerEmail` | `string` Customer email address. |
    | <RequiredStar param="bankCode" /> | `string` Four-character bank code. |
    | `verificationMode` | `string` Bank verification mode. |
    | `customerBankIFSCCode` | `string` Customer bank IFSC. |
    | <RequiredStar param="pgParams" /> | `JSON` Payment gateway parameters. `pgCode` is required. `utilityCode`, `utilityName`, and `payeeId` are optional. |
    | `additionalCharge` | `string` Optional numeric additional charge. |
    | `bufferAmount` | `string` Optional numeric buffer amount. |
    | `planId` | `string` Plan identifier. |
    | `qty` | `string` Quantity. |
    | `priceId` | `string` Price identifier. |
    | `hash` | `string` Optional request hash. This class does not define the hash string. |
    | `portPgs` | `string` Porting gateway list. |
    | `source` | `string` Optional source. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "statusCode": 200,
      "respMessage": "SUCCESS"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `statusCode` | HTTP-style status code. A successful initiation returns `200`. |
    | `respMessage` | Result message. A successful initiation returns `SUCCESS`. |
    | `processor` | Processor name, when the service sets it. |
    | `enachReferenceNumber` | eNACH reference for the mandate, when the service sets it. |
    | `redirectUrl` | URL to continue the bank flow, when the service sets it. |
    | `formPost` | Bank form post. When present, `issuerUrl` is the bank URL and `data` is the form field map. |
  </Tab>
</Tabs>
