---
title: Modify eNACH Merchant
excerpt: Apply an RFC 6902 JSON Patch to an eNACH merchant.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to change selected fields on an eNACH merchant. The body is an RFC 6902 JSON Patch. A successful patch returns HTTP 200 and the saved merchant.

<Cards>
  <Card title="Method">
    PATCH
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
    curl -X PATCH "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY" \
      -H "Content-Type: application/json" \
      -H "clientId: YOUR_CLIENT_ID" \
      -H "hash: YOUR_HASH" \
      -H "idType: merchantAccessKey" \
      -d '[
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ]'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            String body = """
    [
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ]
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY"))
                .method("PATCH", HttpRequest.BodyPublishers.ofString(body));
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
    payload = '''[
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ]'''
    response = requests.request("PATCH", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => '[
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ]',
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
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
        "clientId": "YOUR_CLIENT_ID",
        "hash": "YOUR_HASH",
        "idType": "merchantAccessKey"
      },
      body: JSON.stringify([
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ])
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Patch, "https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY");
    request.Headers.TryAddWithoutValidation("clientId", "YOUR_CLIENT_ID");
    request.Headers.TryAddWithoutValidation("hash", "YOUR_HASH");
    request.Headers.TryAddWithoutValidation("idType", "merchantAccessKey");
    request.Content = new StringContent("""[
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ]""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/merchant/YOUR_ACCESS_KEY")
    request = Net::HTTP::Patch.new(uri)
    request["Content-Type"] = "application/json"
    request["clientId"] = "YOUR_CLIENT_ID"
    request["hash"] = "YOUR_HASH"
    request["idType"] = "merchantAccessKey"
    request.body = %q([
      {
        "op": "replace",
        "path": "/enabled",
        "value": true
      }
    ])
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
    | <RequiredStar param="id" /> | `string` Path. Merchant id or merchant access key. A blank id is rejected. |
    | <RequiredStar param="clientId" /> | `string` Header. Client identifier. |
    | <RequiredStar param="hash" /> | `string` Header. Required by the controller. This controller does not define the hash string. |
    | `idType` | `string` Header. Defaults to `merchantAccessKey`. |
    | <RequiredStar param="op" /> | `string` JSON Patch operation, such as `replace`. |
    | <RequiredStar param="path" /> | `string` Field path, such as `/enabled`. |
    | `value` | Replacement value for the operation. |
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
