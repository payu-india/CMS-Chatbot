---
title: Get Subscription Settings
excerpt: Read retry settings for one configuration type on the merchant in the mid header.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to read subscription retry settings. A successful call returns HTTP 200 and the message Settings fetched successfully.

<Cards>
  <Card title="Method">
    GET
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
    curl -X GET "https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY" \
      -H "mid: 134220"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY"))
                .method("GET", HttpRequest.BodyPublishers.noBody());
                requestBuilder.header("mid", "134220");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY"
    headers = {
        "mid": "134220"
    }
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "GET",
      
      CURLOPT_HTTPHEADER => [
        "mid: 134220"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY", {
      method: "GET",
      headers: {
        "mid": "134220"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY");
    request.Headers.TryAddWithoutValidation("mid", "134220");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/subscription-settings?configType=RETRY")
    request = Net::HTTP::Get.new(uri)
    request["mid"] = "134220"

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
    | <RequiredStar param="configType" /> | `string` Query. Configuration type. Possible values: <ul><li><code>RETRY</code></li><li><code>BULK</code></li><li><code>PG_SILENT_RETRY_REG</code></li><li><code>PG_SILENT_RETRY_REC</code></li></ul> |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Settings fetched successfully",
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
    | `status` | Result of the call. A successful call returns `1`. |
    | `message` | Human-readable result. A fetched setting returns `Settings fetched successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Saved settings. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/get-subscription-settings#result-object-parameters) section. |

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
