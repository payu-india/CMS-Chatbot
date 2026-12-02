---
title: Create a Dynamic Bharat QR
excerpt: "Create a dynamic Bharat QR. The body is forwarded to POST /v1/partner/qr/dbqr."
updatedAt: 2026-12-02T03:45:00.000Z
hidden: true
---

Use this endpoint to create a dynamic Bharat QR. No body field is required. vendorTransactionId, soundBoxTerminalId, expiryTime, and mihpayId are read when present.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/dbqr
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/dbqr` |
| Production Environment | `https://api.payu.in/partner/dbqr` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/dbqr' \
    --header 'Content-Type: application/json' \
    --header 'X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c' \
    --header 'X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --header 'Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --data-raw '{
      "mihpayId": "403993715529984752",
      "vendorTransactionId": "PARTNER_TXN_001",
      "transactionAmount": "100.00",
      "expiryTime": "3600",
      "soundBoxTerminalId": "ABCD1234"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"mihpayId\": \"403993715529984752\", \"vendorTransactionId\": \"PARTNER_TXN_001\", \"transactionAmount\": \"100.00\", \"expiryTime\": \"3600\", \"soundBoxTerminalId\": \"ABCD1234\"}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/dbqr"))
            .header("Content-Type", "application/json")
            .header("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c")
            .header("X-Partner-Token", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123")
            .header("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123")
            .method("POST", HttpRequest.BodyPublishers.ofString(body))
            .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
      }
    }
    ```
    ```python
    import requests

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/dbqr"
    headers = {
        "Content-Type": "application/json",
        "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
        "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
        "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    }
    payload = {
        "mihpayId": "403993715529984752",
        "vendorTransactionId": "PARTNER_TXN_001",
        "transactionAmount": "100.00",
        "expiryTime": "3600",
        "soundBoxTerminalId": "ABCD1234"
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/dbqr",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"mihpayId\": \"403993715529984752\", \"vendorTransactionId\": \"PARTNER_TXN_001\", \"transactionAmount\": \"100.00\", \"expiryTime\": \"3600\", \"soundBoxTerminalId\": \"ABCD1234\"}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json", "X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c", "X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123", "Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/dbqr", {
      method: "POST",
      headers: {
      "Content-Type": "application/json",
      "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
      "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
      "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    },
      body: JSON.stringify({
      "mihpayId": "403993715529984752",
      "vendorTransactionId": "PARTNER_TXN_001",
      "transactionAmount": "100.00",
      "expiryTime": "3600",
      "soundBoxTerminalId": "ABCD1234"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/dbqr");
    request.Headers.TryAddWithoutValidation("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c");
    request.Headers.TryAddWithoutValidation("X-Partner-Token", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Headers.TryAddWithoutValidation("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Content = new StringContent("{\"mihpayId\": \"403993715529984752\", \"vendorTransactionId\": \"PARTNER_TXN_001\", \"transactionAmount\": \"100.00\", \"expiryTime\": \"3600\", \"soundBoxTerminalId\": \"ABCD1234\"}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/dbqr")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["X-PayU-Reseller-UUID"] = "11ed-933c-ece48d50-a41d-023f883eb17c"
    request["X-Partner-Token"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request["Authorization"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request.body = {"mihpayId": "403993715529984752", "vendorTransactionId": "PARTNER_TXN_001", "transactionAmount": "100.00", "expiryTime": "3600", "soundBoxTerminalId": "ABCD1234"}.to_json
    response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: uri.scheme == "https") { |http| http.request(request) }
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
| <RequiredStar param="Content-Type" /> | `string` Send the body as `application/json`. |
| <RequiredStar param="X-PayU-Reseller-UUID" /> | `string` X-PayU-Reseller-UUID. |
| <RequiredStar param="X-Partner-Token" /> | `string` Partner access token. The Partner QR guides send this as `Bearer <token>`. |
| <RequiredStar param="Authorization" /> | `string` HMAC value. Partner QR guides use `hmac username="<client_id>", algorithm="sha512", headers="date", signature="<signature>"`. |
| `X-PayU-Merchant-Key` | `string` X-PayU-Merchant-Key. |
| `X-PayU-Merchant-ID` | `string` X-PayU-Merchant-ID. |
| `date` | `string` Date. |
| `mihpayId` | `string` MihpayId. |
| `vendorTransactionId` | `string` VendorTransactionId. |
| `transactionAmount` | `string` Decimal rupee string, for example "100.00". |
| `expiryTime` | `string` QR validity in seconds. |
| `soundBoxTerminalId` | `string` SoundBoxTerminalId. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "success",
      "result": {
        "qrString": "000201010212..."
      }
    }
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Returned on the dynamic QR payload. The sample value is `success`. |
    | `result` | Object that includes `qrString`. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/partner-dbqr-api#result-object-parameters) section. |

### `result` Object

| **Parameter** | **Description** |
| :------------ | :-------------- |
| `qrString` | QR string returned inside `result`. |
  </Tab>
</Tabs>
