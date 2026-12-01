---
updatedAt: 2026-12-01T09:45:00.000Z
hidden: true
---

# Create a Static QR

Create a reusable static QR for a merchant VPA. Required headers are X-PayU-Reseller-UUID, X-PayU-Merchant-ID, X-Partner-Token, X-Partner-Hash, and X-Partner-Request-ID. The hash is the SHA-512 of `merchantId|rawRequestBody|clientSecret`. That is not `sha512(key|reseller_id|merchant_id|salt)`. The JSON body must include merchantVpa. qrType and udf5 are stored when present. A cached success returns qrString, qrId, and merchantVpa.

Use this endpoint to create a reusable static QR for a merchant VPA.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/staticQr
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/staticQr` |
| Production Environment | `https://api.payu.in/partner/staticQr` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/staticQr' \
    --header 'Content-Type: application/json' \
    --header 'X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c' \
    --header 'X-PayU-Merchant-ID: 8739528' \
    --header 'X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --header 'X-Partner-Hash: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
    --header 'X-Partner-Request-ID: 8739528' \
    --data-raw '{
      "merchantVpa": "merchant@payu",
      "qrType": "UPI",
      "udf5": "web",
      "amount": "1000.00"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"merchantVpa\": \"merchant@payu\", \"qrType\": \"UPI\", \"udf5\": \"web\", \"amount\": \"1000.00\"}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/staticQr"))
            .header("Content-Type", "application/json")
            .header("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c")
            .header("X-PayU-Merchant-ID", "8739528")
            .header("X-Partner-Token", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123")
            .header("X-Partner-Hash", "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
            .header("X-Partner-Request-ID", "8739528")
            .method("POST", HttpRequest.BodyPublishers.ofString(body))
            .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
      }
    }
    ```
    ```python
    import requests

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/staticQr"
    headers = {
        "Content-Type": "application/json",
        "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
        "X-PayU-Merchant-ID": "8739528",
        "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
        "X-Partner-Hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "X-Partner-Request-ID": "8739528"
    }
    payload = {
        "merchantVpa": "merchant@payu",
        "qrType": "UPI",
        "udf5": "web",
        "amount": "1000.00"
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/staticQr",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"merchantVpa\": \"merchant@payu\", \"qrType\": \"UPI\", \"udf5\": \"web\", \"amount\": \"1000.00\"}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json", "X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c", "X-PayU-Merchant-ID: 8739528", "X-Partner-Token: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123", "X-Partner-Hash: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "X-Partner-Request-ID: 8739528"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/staticQr", {
      method: "POST",
      headers: {
      "Content-Type": "application/json",
      "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
      "X-PayU-Merchant-ID": "8739528",
      "X-Partner-Token": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
      "X-Partner-Hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "X-Partner-Request-ID": "8739528"
    },
      body: JSON.stringify({
      "merchantVpa": "merchant@payu",
      "qrType": "UPI",
      "udf5": "web",
      "amount": "1000.00"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/staticQr");
    request.Headers.TryAddWithoutValidation("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c");
    request.Headers.TryAddWithoutValidation("X-PayU-Merchant-ID", "8739528");
    request.Headers.TryAddWithoutValidation("X-Partner-Token", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Headers.TryAddWithoutValidation("X-Partner-Hash", "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855");
    request.Headers.TryAddWithoutValidation("X-Partner-Request-ID", "8739528");
    request.Content = new StringContent("{\"merchantVpa\": \"merchant@payu\", \"qrType\": \"UPI\", \"udf5\": \"web\", \"amount\": \"1000.00\"}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/staticQr")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["X-PayU-Reseller-UUID"] = "11ed-933c-ece48d50-a41d-023f883eb17c"
    request["X-PayU-Merchant-ID"] = "8739528"
    request["X-Partner-Token"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request["X-Partner-Hash"] = "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    request["X-Partner-Request-ID"] = "8739528"
    request.body = {"merchantVpa": "merchant@payu", "qrType": "UPI", "udf5": "web", "amount": "1000.00"}.to_json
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
| <RequiredStar param="X-PayU-Merchant-ID" /> | `string` X-PayU-Merchant-ID. |
| <RequiredStar param="X-Partner-Token" /> | `string` X-Partner-Token. |
| <RequiredStar param="X-Partner-Hash" /> | `string` SHA-512 of `merchantId\|rawRequestBody\|clientSecret`. That is not `sha512(key\|reseller_id\|merchant_id\|salt)`. |
| <RequiredStar param="X-Partner-Request-ID" /> | `string` X-Partner-Request-ID. |
| <RequiredStar param="merchantVpa" /> | `string` Uniqueness key for the static QR. |
| `qrType` | `string` QrType. |
| `udf5` | `string` Udf5. |
| `amount` | `string` Passed through in the raw body to generateInstaAccount when you set it. Not validated in generateStaticQr. |


  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "qrString": "merchant@payu",
      "qrId": "QR_1001",
      "merchantVpa": "merchant@payu"
    }
    ```
    ```json Error Response
    {
      "error": "merchantVpa is required in request body"
    }
    ```
    ```json Error Response
    {
      "error": "Invalid Hash"
    }
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
| `200` | Stored or newly created QR. Cache payload fields are qrString, qrId, and merchantVpa. |
| `400` | merchantVpa is missing, or the merchant id is unknown. |
| `403` | X-Partner-Hash did not match. |


  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="merchantVpa is missing, or the merchant id is unknown" icon="fa-bug">
  ```json Error Response
    {
      "error": "merchantVpa is required in request body"
    }
    ```

  **Reason:** merchantVpa is missing, or the merchant id is unknown.

  **Recommended Fix:** merchantVpa is missing, or the merchant id is unknown.
</Accordion>
<Accordion title="X-Partner-Hash did not match" icon="fa-bug">
  ```json Error Response
    {
      "error": "Invalid Hash"
    }
    ```

  **Reason:** X-Partner-Hash did not match.

  **Recommended Fix:** X-Partner-Hash did not match.
</Accordion>
