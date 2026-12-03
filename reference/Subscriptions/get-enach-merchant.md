---
title: Get eNACH Merchant
excerpt: Fetch an eNACH merchant by merchant id or merchant access key.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to fetch an eNACH merchant. The default lookup is the merchant access key.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/merchant/{id}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/merchant/{id}` |
| Production Environment | `https://info.payu.in/subscription_service/enach/merchant/{id}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY"))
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

    url = "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY"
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
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY",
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
    const response = await fetch("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY", {
      method: "GET",
      headers: {
        "idType": "merchantAccessKey"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY");
    request.Headers.TryAddWithoutValidation("idType", "merchantAccessKey");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY")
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
    | <RequiredStar param="id" /> | `string` Path. Merchant id or merchant access key. |
    | `idType` | `string` Header. `merchantAccessKey` or `merchantId`. Defaults to `merchantAccessKey`. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "clientId": "YOUR_CLIENT_ID",
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "enabled": true,
      "isPrioritySettlementEnabled": false,
      "merchantSecretKey": "YOUR_MERCHANT_SECRET"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `clientId` | Client identifier. |
    | `merchantId` | Merchant identifier. |
    | `name` | Merchant name. |
    | `categoryCode` | Merchant category code. |
    | `categoryDesc` | Category description, when set. |
    | `merchantAccessKey` | Merchant access key. |
    | `enabled` | Whether the merchant is enabled. |
    | `mode` | Merchant mode. |
    | `isPrioritySettlementEnabled` | Whether priority settlement is enabled. |
    | `merchantSecretKey` | Merchant secret returned by this endpoint. Store it securely. The sample uses a placeholder. |
  </Tab>
</Tabs>
