---
updatedAt: 2026-12-01T09:45:00.000Z
hidden: true
---

# Get Payment Link Metadata

Read payment link metadata. The query parameter is payment_link. merchant_id and txnid are not read. The JSON returned is amount, currency, description, payment_link_id, payment_link_status, and expiry_time.

Use this endpoint to read payment link metadata.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /partner/payment-link/metadata
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID` |
| Production Environment | `https://api.payu.in/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request GET 'https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID' \
    --header 'Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID"))
            .header("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123")
            .method("GET", HttpRequest.BodyPublishers.noBody())
            .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
      }
    }
    ```
    ```python
    import requests

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID"
    headers = {
        "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    }
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID",
      CURLOPT_CUSTOMREQUEST => "GET",
      CURLOPT_HTTPHEADER => ["Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID", {
      method: "GET",
      headers: {
      "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID");
    request.Headers.TryAddWithoutValidation("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/payment-link/metadata?payment_link=https://u.payu.in/PAYUID")
    request = Net::HTTP::Get.new(uri)
    request["Authorization"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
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
| <RequiredStar param="Authorization" /> | `string` Partner access token. Send as Authorization Bearer token. |
| <RequiredStar param="payment_link" /> | `string` Payment link URL. Empty values raise a bad-request MetaException. |


  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "amount": 1000.0,
      "currency": "INR",
      "description": "Order 1001",
      "payment_link_id": "https://u.payu.in/PAYUID",
      "payment_link_status": "active",
      "expiry_time": 1735689600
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
| `amount` | Amount. |
| `currency` | Currency. |
| `description` | Description. |
| `payment_link_id` | Payment link id. |
| `payment_link_status` | Payment link status. |
| `expiry_time` | Expiry converted to epoch by convertStringDateToEpoch. |


  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Invalid Auth token" icon="fa-bug">
  ```json Error Response
    {
      "error": "Invalid Auth token"
    }
    ```

  **Reason:** Invalid Auth token.

  **Recommended Fix:** Invalid Auth token.
</Accordion>
