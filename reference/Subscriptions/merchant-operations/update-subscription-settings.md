---
title: Update Subscription Settings
excerpt: Save retry settings for the merchant in the mid header. A saved setting returns Settings saved successfully.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to save subscription retry settings. A successful save returns HTTP 200 and the message Settings saved successfully.

<Cards>
  <Card title="Method">
    PUT
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/subscription-settings
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/subscription-settings` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/subscription-settings` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X PUT "https://test.payu.in/subscription_service/api/v1/subscription-settings" \
      -H "Content-Type: application/json" \
      -H "mid: 134220" \
      -d '{
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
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
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/subscription-settings"))
                .method("PUT", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
                requestBuilder.header("mid", "134220");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/subscription-settings"
    headers = {
        "Content-Type": "application/json",
        "mid": "134220"
    }
    payload = '''{
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
    }'''
    response = requests.request("PUT", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/subscription-settings",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "PUT",
      CURLOPT_POSTFIELDS => '{
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
    }',
      CURLOPT_HTTPHEADER => [
        "Content-Type: application/json",
        "mid: 134220"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/subscription-settings", {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        "mid": "134220"
      },
      body: JSON.stringify({
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Put, "https://test.payu.in/subscription_service/api/v1/subscription-settings");
    request.Headers.TryAddWithoutValidation("mid", "134220");
    request.Content = new StringContent("""{
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/subscription-settings")
    request = Net::HTTP::Put.new(uri)
    request["Content-Type"] = "application/json"
    request["mid"] = "134220"
    request.body = %q({
      "type": "RETRY",
      "enabled": true,
      "retryType": "NO_RETRY",
      "retryActionOnMax": "UNPAID"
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
    | <RequiredStar param="mid" /> | `string` Header. Merchant ID. |
    | <RequiredStar param="type" /> | `string` Configuration type. Possible values: <ul><li><code>RETRY</code></li><li><code>BULK</code></li><li><code>PG_SILENT_RETRY_REG</code></li><li><code>PG_SILENT_RETRY_REC</code></li></ul> |
    | <RequiredStar param="enabled" /> | `boolean` Whether the setting is enabled. |
    | <RequiredStar param="retryType" /> | `string` Retry type. Possible values: <ul><li><code>CUSTOM</code></li><li><code>SMART</code></li><li><code>NO_RETRY</code></li><li><code>PD_RETRY</code></li></ul> |
    | `skipWeekends` | `boolean` Skip weekend days. |
    | `skipHolidays` | `boolean` Skip holidays. |
    | `prioritizeSalaryDays` | `boolean` Try salary days first. |
    | `retryCutoffTime` | `string` Cutoff time, `HH:mm`. |
    | <RequiredStar param="retryActionOnMax" /> | `string` Action after the last retry. Possible values: <ul><li><code>UNPAID</code></li><li><code>CANCEL</code></li><li><code>PAID</code></li></ul> |
    | `retryConfiguration` | `JSON` Required when `retryType` is `CUSTOM`. Map of billing cycle to retry settings. `maxRetryAttempts` must be 0 or greater. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Settings saved successfully",
      "traceId": "7f3c1a9e4b2d4c88",
      "result": {
        "merchantId": "134220",
        "type": "RETRY",
        "enabled": true,
        "retryType": "NO_RETRY",
        "retryActionOnMax": "UNPAID"
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful save returns `1`. |
    | `message` | Human-readable result. A saved setting returns `Settings saved successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Saved settings. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/update-subscription-settings#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. |
    | `type` | Configuration type. Possible values: <ul><li><code>RETRY</code></li><li><code>BULK</code></li><li><code>PG_SILENT_RETRY_REG</code></li><li><code>PG_SILENT_RETRY_REC</code></li></ul> |
    | `enabled` | Whether the setting is enabled. |
    | `retryType` | Retry type. Possible values: <ul><li><code>CUSTOM</code></li><li><code>SMART</code></li><li><code>NO_RETRY</code></li><li><code>PD_RETRY</code></li></ul> |
    | `skipWeekends` | Whether weekend days are skipped. |
    | `skipHolidays` | Whether holidays are skipped. |
    | `prioritizeSalaryDays` | Whether salary days are tried first. |
    | `retryCutoffTime` | Cutoff time, formatted `HH:mm`. |
    | `retryActionOnMax` | Action after the last retry. Possible values: <ul><li><code>UNPAID</code></li><li><code>CANCEL</code></li><li><code>PAID</code></li></ul> |
    | `version` | Settings version. |
    | `retryConfiguration` | Map of billing cycle to retry settings. Required when `retryType` is `CUSTOM`. Billing cycles: <ul><li><code>MONTHLY</code></li><li><code>ADHOC</code></li><li><code>YEARLY</code></li><li><code>DAILY</code></li><li><code>WEEKLY</code></li><li><code>ONCE</code></li></ul> |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="retryConfiguration is required when retryMode is CUSTOM" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "retryConfiguration is required when retryMode is CUSTOM",
    "errorCode": "CONFIG_ERROR",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```

  **Reason:** This error occurs when `retryType` is `CUSTOM` and `retryConfiguration` is missing. The HTTP status is 400.

  **Recommended Fix:** Send `retryConfiguration` for a `CUSTOM` retry type, or send `retryType` as `NO_RETRY`.
</Accordion>
