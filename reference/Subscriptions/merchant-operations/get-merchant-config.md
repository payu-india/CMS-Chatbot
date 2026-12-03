---
title: Get Merchant Config
excerpt: Read the subscription notification config for one merchant id.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to read a merchant notification config. A successful read returns HTTP 200 and the message Merchant config fetched successfully.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/merchants/{merchantId}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/merchants/{merchantId}` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/merchants/{merchantId}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/api/v1/merchants/134220"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants/134220"))
                .method("GET", HttpRequest.BodyPublishers.noBody());

            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/merchants/134220"
    headers = {}
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants/134220",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "GET",
      
      CURLOPT_HTTPHEADER => [

      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants/134220", {
      method: "GET",
      headers: {}
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/merchants/134220");


    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants/134220")
    request = Net::HTTP::Get.new(uri)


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
    | <RequiredStar param="merchantId" /> | `long` Path. Merchant identifier. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Merchant config fetched successfully",
      "traceId": "7f3c1a9e4b2d4c88",
      "result": {
        "merchantId": 134220,
        "merchantEmail": "merchant@example.com",
        "defaultCallback": "https://example.com/callback",
        "notificationTypes": [
          "INVOICE_PAID"
        ],
        "scheduleEnabled": true
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful call returns `1`. |
    | `message` | Human-readable result. A fetched config returns `Merchant config fetched successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Saved merchant config. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/get-merchant-config#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. |
    | `merchantEmail` | Merchant email address. |
    | `defaultCallback` | Callback URL stored for the merchant. |
    | `notificationTypes` | Notification types enabled for the merchant. |
    | `scheduleEnabled` | Whether the merchant schedule is enabled. |
  </Tab>
</Tabs>
