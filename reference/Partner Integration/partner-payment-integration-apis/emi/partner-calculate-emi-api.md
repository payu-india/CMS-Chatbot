---
updatedAt: 2026-12-01T09:45:00.000Z
hidden: true
---

# Calculate EMI

Calculate EMI for a merchant. merchant_id is required and must be digits. reseller_id is removed before the downstream call. Other fields are forwarded after merchant_id is removed. amount and bankcode are not validated here.

Use this endpoint to calculate EMI for a merchant.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/calculateEmi
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi` |
| Production Environment | `https://api.payu.in/partner/calculateEmi` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --data-raw '{
      "merchant_id": "8739528",
      "amount": "1000.00",
      "bankcode": "HDFC",
      "reseller_id": "11ed-933c-ece48d50-a41d-023f883eb17c"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"merchant_id\": \"8739528\", \"amount\": \"1000.00\", \"bankcode\": \"HDFC\", \"reseller_id\": \"11ed-933c-ece48d50-a41d-023f883eb17c\"}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi"))
            .header("Content-Type", "application/json")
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

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi"
    headers = {
        "Content-Type": "application/json",
        "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    }
    payload = {
        "merchant_id": "8739528",
        "amount": "1000.00",
        "bankcode": "HDFC",
        "reseller_id": "11ed-933c-ece48d50-a41d-023f883eb17c"
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"merchant_id\": \"8739528\", \"amount\": \"1000.00\", \"bankcode\": \"HDFC\", \"reseller_id\": \"11ed-933c-ece48d50-a41d-023f883eb17c\"}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json", "Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi", {
      method: "POST",
      headers: {
      "Content-Type": "application/json",
      "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    },
      body: JSON.stringify({
      "merchant_id": "8739528",
      "amount": "1000.00",
      "bankcode": "HDFC",
      "reseller_id": "11ed-933c-ece48d50-a41d-023f883eb17c"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi");
    request.Headers.TryAddWithoutValidation("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Content = new StringContent("{\"merchant_id\": \"8739528\", \"amount\": \"1000.00\", \"bankcode\": \"HDFC\", \"reseller_id\": \"11ed-933c-ece48d50-a41d-023f883eb17c\"}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/calculateEmi")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["Authorization"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request.body = {"merchant_id": "8739528", "amount": "1000.00", "bankcode": "HDFC", "reseller_id": "11ed-933c-ece48d50-a41d-023f883eb17c"}.to_json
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
| <RequiredStar param="Authorization" /> | `string` Partner access token. Send as Authorization Bearer token. |
| <RequiredStar param="merchant_id" /> | `string` Merchant id. |
| `amount` | `string` Forwarded. Not validated in PartnerService.calculateEmi. |
| `bankcode` | `string` Forwarded. Not validated in PartnerService.calculateEmi. |
| `reseller_id` | `string` Removed before the downstream EMI call. |


  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Error Response
    {
      "error": "merchant_id param is missing in the body"
    }
    ```
    ```json Error Response
    {
      "error": "Invalid Auth token"
    }
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
| `200` | EMI calculator JSON, passed through. |
| `400` | merchant_id is missing or not digits. |
| `401` | Invalid bearer token. |


  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="merchant_id is missing or not digits" icon="fa-bug">
  ```json Error Response
    {
      "error": "merchant_id param is missing in the body"
    }
    ```

  **Reason:** merchant_id is missing or not digits.

  **Recommended Fix:** merchant_id is missing or not digits.
</Accordion>
<Accordion title="Invalid bearer token" icon="fa-bug">
  ```json Error Response
    {
      "error": "Invalid Auth token"
    }
    ```

  **Reason:** Invalid bearer token.

  **Recommended Fix:** Invalid bearer token.
</Accordion>
