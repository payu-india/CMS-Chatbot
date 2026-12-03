---
title: Get eNACH Payment
excerpt: Fetch one eNACH payment by its transaction identifier. The body is a one-item list.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to fetch an eNACH payment. A successful payment returns status SUCCESS and status code 0. The response is a list with one item.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/payment/{txnId}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/payment/{txnId}` |
| Production Environment | `https://info.payu.in/subscription_service/enach/payment/{txnId}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/enach/payment/403993715524262603" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/enach/payment/403993715524262603"))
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

    url = "https://test.payu.in/subscription_service/enach/payment/403993715524262603"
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
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/payment/403993715524262603",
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
    const response = await fetch("https://test.payu.in/subscription_service/enach/payment/403993715524262603", {
      method: "GET",
      headers: {
        "idType": "merchantAccessKey"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/enach/payment/403993715524262603");
    request.Headers.TryAddWithoutValidation("idType", "merchantAccessKey");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/payment/403993715524262603")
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
    | <RequiredStar param="txnId" /> | `string` Path. Payment identifier. |
    | `idType` | `string` Header. How to read the path id. Defaults to `merchantAccessKey`. |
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
        "notificationType": "PAYMENT_INQUIRY",
        "merchantAccessKey": "YOUR_ACCESS_KEY",
        "clientRequestId": "403993715524262603",
        "umrn": "YOUR_UMRN",
        "enachReferenceNumber": "ENACH1001",
        "currency": "INR",
        "amount": "499.00",
        "status": "SUCCESS",
        "statusCode": "0"
      }
    ]
    ```

  </Tab>

  <Tab title="Parameters and Description">
    The response is a list with one payment object.

    ### `payment` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `notificationType` | Always `PAYMENT_INQUIRY`. |
    | `merchantAccessKey` | Merchant access key. |
    | `clientRequestId` | PayU identifier of the payment. |
    | `umrn` | UMRN of the mandate. |
    | `enachReferenceNumber` | eNACH reference of the payment. |
    | `bankReferenceNumber` | Bank reference number. |
    | `currency` | Currency code. |
    | `amount` | Payment amount. |
    | `status` | Legacy payment status. A successful payment returns `SUCCESS`. |
    | `statusCode` | Legacy status code. A successful payment returns `0`. |
    | `respMessage` | Status message. For a failed payment this is the friendly error text. |
    | `processor` | Legacy processor name. |
    | `mandateRequestId` | Mandate eNACH identifier. |
    | `accountNumber` | Customer account number. |
    | `ifscCode` | Customer bank IFSC. |
    | `createdDate` | Created time, formatted `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` without a zone conversion. |
    | `modifiedDate` | Updated time, in the same format as `createdDate`. |
    | `bankProcessedDate` | Bank processed time, in the same format as `createdDate`. |
  </Tab>
</Tabs>
