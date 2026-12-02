---
title: Verify an Omnichannel Transaction
excerpt: Use this endpoint to verify an omnichannel transaction.
updatedAt: 2026-12-02T03:45:00.000Z
hidden: true
---

# Verify an Omnichannel Transaction

The body is not validated. txnId is forwarded with the rest of the body to the Bharat QR status command.

Use this endpoint to verify an omnichannel transaction.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/transaction/verifyStatus
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus` |
| Production Environment | `https://api.payu.in/partner/transaction/verifyStatus` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus' \
    --header 'Content-Type: application/json' \
    --header 'X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c' \
    --header 'X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --header 'Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --data-raw '{
      "txnId": [
        "PARTNER_TXN_001"
      ]
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"txnId\": [\"PARTNER_TXN_001\"]}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus"))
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

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus"
    headers = {
        "Content-Type": "application/json",
        "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
        "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
        "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    }
    payload = {
        "txnId": [
            "PARTNER_TXN_001"
        ]
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"txnId\": [\"PARTNER_TXN_001\"]}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json", "X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c", "X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123", "Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus", {
      method: "POST",
      headers: {
      "Content-Type": "application/json",
      "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
      "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
      "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    },
      body: JSON.stringify({
      "txnId": [
        "PARTNER_TXN_001"
      ]
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus");
    request.Headers.TryAddWithoutValidation("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c");
    request.Headers.TryAddWithoutValidation("X-Partner-Token", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Headers.TryAddWithoutValidation("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Content = new StringContent("{\"txnId\": [\"PARTNER_TXN_001\"]}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/transaction/verifyStatus")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["X-PayU-Reseller-UUID"] = "11ed-933c-ece48d50-a41d-023f883eb17c"
    request["X-Partner-Token"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request["Authorization"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request.body = {"txnId": ["PARTNER_TXN_001"]}.to_json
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
| `X-PayU-Merchant-ID` | `string` Header name in PartnerConstants is X-PayU-Merchant-ID. |
| `date` | `string` Date. |
| `txnId` | `array of string` Transaction ids forwarded to the Bharat QR status command. PartnerService does not require this field. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```text Response
    Bharat QR status JSON, passed through.
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
| `200` | Bharat QR status JSON, passed through. |
  </Tab>
</Tabs>
