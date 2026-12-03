---
title: Get eNACH Mandate
excerpt: Fetch one eNACH mandate by its identifier. The body is a one-item list.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to fetch an eNACH mandate. An active mandate returns status SUCCESS and status code 0. The response is a list with one item.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/mandate/{id}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/mandate/{id}` |
| Production Environment | `https://info.payu.in/subscription_service/enach/mandate/{id}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/enach/mandate/ENACH1001" \
      -H "idType: merchantAccessKey"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/mandate/ENACH1001"))
                .method("GET", HttpRequest.BodyPublishers.noBody());
                requestBuilder.header("idType", "merchantAccessKey");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/enach/mandate/ENACH1001"
    headers = {
        "idType": "merchantAccessKey"
    }
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/mandate/ENACH1001",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "GET",
      
      CURLOPT_HTTPHEADER => [
        "idType: merchantAccessKey"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/enach/mandate/ENACH1001", {
      method: "GET",
      headers: {
        "idType": "merchantAccessKey"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/enach/mandate/ENACH1001");
    request.Headers.TryAddWithoutValidation("idType", "merchantAccessKey");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/mandate/ENACH1001")
    request = Net::HTTP::Get.new(uri)
    request["idType"] = "merchantAccessKey"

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
    | <RequiredStar param="id" /> | `string` Path. Mandate identifier. |
    | `idType` | `string` Header. How to read `id`. Defaults to `merchantAccessKey`. |
    | `merchantAccessKey` | `string` Header. Merchant access key. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    [
      {
        "notificationType": "MANDATE_INQUIRY",
        "status": "SUCCESS",
        "statusCode": "0",
        "umrn": "YOUR_UMRN",
        "enachReferenceNumber": "ENACH1001",
        "amount": "499.00",
        "clientRequestId": "403993715524262603",
        "merchantRequestId": "mer_req_1001",
        "customerName": "Test Customer",
        "customerAccountType": "SAVINGS",
        "currency": "INR",
        "setupAmount": "499.00",
        "setupCurrency": "INR",
        "merchantAccessKey": "YOUR_ACCESS_KEY",
        "billingCycle": "MONTHLY",
        "billingInterval": 1,
        "paymentStartDate": "2026-12-20",
        "customerAccountNo": "XXXXXXXX7890",
        "bankCode": "TEST",
        "createdDate": "2026-12-03T09:00:00.000Z",
        "modifiedDate": "2026-12-03T09:00:00.000Z"
      }
    ]
    ```

  </Tab>

  <Tab title="Parameters and Description">
    The response is a list with one mandate object.

    ### `mandate` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `notificationType` | Always `MANDATE_INQUIRY`. |
    | `status` | Legacy mandate status. An active mandate returns `SUCCESS`. |
    | `statusCode` | Legacy status code. An active mandate returns `0`. |
    | `respMessage` | Status message stored on the mandate. |
    | `umrn` | UMRN of the mandate. |
    | `enachReferenceNumber` | eNACH reference number. |
    | `amount` | Mandate amount. |
    | `clientRequestId` | Client request identifier. |
    | `merchantRequestId` | Merchant request identifier. |
    | `customerName` | Customer name. |
    | `customerAccountType` | Customer account type. |
    | `currency` | Currency code. |
    | `processor` | Legacy processor name. |
    | `setupAmount` | Setup amount. |
    | `setupCurrency` | Setup currency. |
    | `merchantAccessKey` | Merchant access key. |
    | `billingCycle` | Billing cycle. |
    | `bankReferenceNumber` | Bank reference number. |
    | `billingInterval` | Billing interval. |
    | `paymentStartDate` | Start date, formatted `yyyy-MM-dd`. |
    | `paymentEndDate` | End date, formatted `yyyy-MM-dd`. |
    | `customerAccountNo` | Masked customer account number. |
    | `bankCode` | Customer bank code. The sample uses `TEST`. |
    | `createdDate` | Created time, formatted `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` without a zone conversion. |
    | `modifiedDate` | Updated time, in the same format as `createdDate`. |
  </Tab>
</Tabs>
