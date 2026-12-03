---
title: Update Merchant Config
excerpt: Change the callback, notification types, or schedule flag on an existing merchant config.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to update a merchant notification config. A successful update returns HTTP 200 and the message Merchant config updated successfully.

<Cards>
  <Card title="Method">
    PUT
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
    curl -X PUT "https://test.payu.in/subscription_service/api/v1/merchants/134220" \
      -H "Content-Type: application/json" \
      -d '{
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
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants/134220"))
                .method("PUT", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/merchants/134220"
    headers = {
        "Content-Type": "application/json"
    }
    payload = '''{
      "defaultCallback": "https://example.com/callback",
      "notificationTypes": [
        "INVOICE_PAID"
      ],
      "scheduleEnabled": true
    }'''
    response = requests.request("PUT", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants/134220",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => '{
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants/134220", {
      method: "PUT",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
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
    var request = new HttpRequestMessage(HttpMethod.Put, "https://test.payu.in/subscription_service/api/v1/merchants/134220");

    request.Content = new StringContent("""{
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

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants/134220")
    request = Net::HTTP::Put.new(uri)
    request["Content-Type"] = "application/json"
    request.body = %q({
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
    | <RequiredStar param="merchantId" /> | `long` Path. Merchant identifier. |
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
      "message": "Merchant config updated successfully",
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
    | `message` | Human-readable result. An updated config returns `Merchant config updated successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Saved merchant config. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/update-merchant-config#result-object-parameters) section. |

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
