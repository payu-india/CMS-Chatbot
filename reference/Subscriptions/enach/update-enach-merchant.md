---
title: Update eNACH Merchant
excerpt: Replace the stored eNACH merchant fields after the client hash is validated.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to update an eNACH merchant. A successful update returns HTTP 200 and the saved merchant.

<Cards>
  <Card title="Method">
    PUT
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
    curl -X PUT "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY" \
      -H "Content-Type: application/json" \
      -H "clientId: YOUR_CLIENT_ID" \
      -H "hash: YOUR_HASH" \
      -H "idType: merchantAccessKey" \
      -d '{
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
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
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY"))
                .method("PUT", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
                requestBuilder.header("clientId", "YOUR_CLIENT_ID");
                requestBuilder.header("hash", "YOUR_HASH");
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
        "Content-Type": "application/json",
        "clientId": "YOUR_CLIENT_ID",
        "hash": "YOUR_HASH",
        "idType": "merchantAccessKey"
    }
    payload = '''{
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
    }'''
    response = requests.request("PUT", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => '{
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
    }',
      CURLOPT_HTTPHEADER => [
        "Content-Type: application/json",
        "clientId: YOUR_CLIENT_ID",
        "hash: YOUR_HASH",
        "idType: merchantAccessKey"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY", {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        "clientId": "YOUR_CLIENT_ID",
        "hash": "YOUR_HASH",
        "idType": "merchantAccessKey"
      },
      body: JSON.stringify({
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Put, "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY");
    request.Headers.TryAddWithoutValidation("clientId", "YOUR_CLIENT_ID");
    request.Headers.TryAddWithoutValidation("hash", "YOUR_HASH");
    request.Headers.TryAddWithoutValidation("idType", "merchantAccessKey");
    request.Content = new StringContent("""{
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY")
    request = Net::HTTP::Put.new(uri)
    request["Content-Type"] = "application/json"
    request["clientId"] = "YOUR_CLIENT_ID"
    request["hash"] = "YOUR_HASH"
    request["idType"] = "merchantAccessKey"
    request.body = %q({
      "merchantId": 134220,
      "name": "Test Merchant",
      "categoryCode": "4814",
      "enabled": true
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
    | <RequiredStar param="id" /> | `string` Path. Merchant id or merchant access key. |
    | `idType` | `string` Header. `merchantAccessKey` or `merchantId`. Defaults to `merchantAccessKey`. When `idType` is `merchantId`, `id` must be numeric. |
    | <RequiredStar param="clientId" /> | `string` Header. Client identifier. |
    | <RequiredStar param="hash" /> | `string` Header. Required by the controller. This controller does not define the hash string. |
    | <RequiredStar param="merchantId" /> | `integer` Merchant identifier. |
    | `name` | `string` Merchant name, up to 256 characters. |
    | <RequiredStar param="categoryCode" /> | `string` Merchant category code. |
    | `enabled` | `boolean` Whether the merchant is enabled. |
    | `mode` | `string` Merchant mode. |
    | `isPrioritySettlementEnabled` | `boolean` Whether priority settlement is enabled. |
    | `merchantAccessKey` | `string` Merchant access key. |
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
