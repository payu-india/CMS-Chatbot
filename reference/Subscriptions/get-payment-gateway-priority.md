---
title: Get Payment Gateway Priority
excerpt: Resolve the payment gateway ids used for a silent retry on the merchant in the mid header.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to read the payment gateway priority for a silent retry. A successful call returns HTTP 200 and the message PG priority fetched successfully.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/subscription-settings/pg-priority
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/subscription-settings/pg-priority` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN"))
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

    url = "https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN"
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
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN",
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN", {
      method: "GET",
      headers: {
        "mid": "134220"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN");
    request.Headers.TryAddWithoutValidation("mid", "134220");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/subscription-settings/pg-priority?error=insufficient%20balance&configType=PG_SILENT_RETRY_REC&configSubType=SAME_PG&mode=UPI&paymentStep=AUTHN")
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
    | <RequiredStar param="error" /> | `string` Query. Error code or description used to resolve the mapping. |
    | <RequiredStar param="configType" /> | `string` Query. Silent retry configuration type. |
    | <RequiredStar param="configSubType" /> | `string` Query. `SAME_PG` or `CROSS_PG`. |
    | <RequiredStar param="mode" /> | `string` Query. `CREDIT_CARD`, `DEBIT_CARD`, or `UPI`. |
    | <RequiredStar param="paymentStep" /> | `string` Query. `AUTHN` or `AUTHZ`. |
    | `cardCategory` | `string` Query. Required for card modes. |
    | `cardNetwork` | `string` Query. Required for card modes. |
    | `issuingBank` | `string` Query. Issuing bank. A blank value is treated as `DEFAULT`. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "PG priority fetched successfully",
      "traceId": "7f3c1a9e4b2d4c88",
      "result": {
        "merchantId": "134220",
        "configType": "PG_SILENT_RETRY_REC",
        "configSubType": "SAME_PG",
        "mode": "UPI",
        "paymentStep": "AUTHN",
        "issuingBank": "DEFAULT",
        "pgIds": [
          1
        ],
        "source": "MERCHANT"
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful call returns `1`. |
    | `message` | Human-readable result. A resolved priority returns `PG priority fetched successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Resolved priority. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/get-payment-gateway-priority#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. |
    | `configType` | Silent retry configuration type. |
    | `configSubType` | Sub-type, such as `SAME_PG` or `CROSS_PG`. |
    | `mode` | Payment mode. |
    | `paymentStep` | Payment step, `AUTHN` or `AUTHZ`. |
    | `cardCategory` | Card category, when the mode is a card. |
    | `cardNetwork` | Card network, when the mode is a card. |
    | `issuingBank` | Issuing bank. `DEFAULT` when the request omits it. |
    | `pgIds` | Payment gateway ids in priority order. |
    | `source` | Where the priority was read. `MERCHANT` when the merchant config is present, otherwise `SI_CONFIG`. |
  </Tab>
</Tabs>
