---
title: Create Merchant Config
excerpt: Create the subscription notification config for a merchant. A created config returns Merchant config created successfully.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to create a merchant notification config. A successful create returns HTTP 200 and the message Merchant config created successfully.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/merchants
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/merchants` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/merchants` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/api/v1/merchants" \
      -H "Content-Type: application/json" \
      -d '{
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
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
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants"))
                .method("POST", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/merchants"
    headers = {
        "Content-Type": "application/json"
    }
    payload = '''{
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => '{
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }',
      CURLOPT_HTTPHEADER => [
        "Content-Type: application/json"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/api/v1/merchants");

    request.Content = new StringContent("""{
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request.body = %q({
      "merchantId": 134220,
      "merchantEmail": "merchant@example.com",
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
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
    | <RequiredStar param="merchantId" /> | `long` Merchant identifier. |
    | <RequiredStar param="merchantEmail" /> | `string` Merchant email address. |
    | `defaultCallback` | `string` Callback URL. |
    | `notificationTypes` | `array of string` Notification types. Possible values: <ul><li><code>INVOICE_PAID</code></li><li><code>INVOICE_FAILED</code></li><li><code>INVOICE_PAID_TO_CONSUMER</code></li><li><code>SUBSCRIPTION_CREATE_TO_CONSUMER</code></li><li><code>SUBSCRIPTION_UPDATE_TO_CONSUMER</code></li><li><code>INVOICE_DUE_HTTP</code></li><li><code>INVOICE_PAID_HTTP</code></li><li><code>INVOICE_FAILED_HTTP</code></li><li><code>INVOICE_PAID_HTTP_V2</code></li><li><code>INVOICE_FAILED_HTTP_V2</code></li><li><code>INVOICE_DUE</code></li><li><code>CONSENT_TXN_REFUND_HTTP</code></li><li><code>SUBSCRIPTION_DEFINED_HTTP</code></li><li><code>SUBSCRIPTION_ENABLED_HTTP</code></li><li><code>SUBSCRIPTION_COMPLETED_HTTP</code></li><li><code>SUBSCRIPTION_CANCELLED_HTTP</code></li><li><code>PREDEBIT_SUCCESS_HTTP</code></li><li><code>PREDEBIT_FAILED_HTTP</code></li></ul> |
    | `scheduleEnabled` | `boolean` Whether the schedule is enabled. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Merchant config created successfully",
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
    | `message` | Human-readable result. A created config returns `Merchant config created successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Saved merchant config. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/create-merchant-config#result-object-parameters) section. |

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
