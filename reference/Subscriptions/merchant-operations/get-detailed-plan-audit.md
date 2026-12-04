---
title: Get Detailed Plan Audit
excerpt: Read a detailed audit trail with result code 0 and a success result message.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to read a detailed audit trail for a subscription entity. A successful call returns result message success and result code 0.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/plans/audit/detailed
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/plans/audit/detailed` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/plans/audit/detailed` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821"))
                .method("GET", HttpRequest.BodyPublishers.noBody());

            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821"
    headers = {}
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "GET",
      
      CURLOPT_HTTPHEADER => [

      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821", {
      method: "GET",
      headers: {}
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821");


    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans/audit/detailed?entity=SubscriptionPlan&id=4821")
    request = Net::HTTP::Get.new(uri)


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
    | <RequiredStar param="entity" /> | `string` Query. Entity class name, such as `SubscriptionPlan` or `SubscriptionPlanPricing`. |
    | <RequiredStar param="id" /> | `long` Query. Identifier of the entity. |
    | `version` | `long` Query. Revision to return. Omit it to return the trail. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "resultMessage": "success",
      "resultCode": 0,
      "traceId": "7f3c1a9e4b2d4c88",
      "result": [
        {
          "revisionId": 1,
          "entityId": "4821",
          "actionType": "CREATE",
          "changedBy": "134220",
          "changedAt": "2026-12-03T09:00:00"
        }
      ]
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `resultMessage` | Result text. A successful trail returns `success`. |
    | `resultCode` | Result code. A successful trail returns `0`. |
    | `traceId` | Trace identifier generated for this call. |
    | `result` | Audit entries. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/get-detailed-plan-audit#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `revisionId` | Revision identifier. |
    | `tableName` | Table that changed. |
    | `entityId` | Identifier of the audited row. |
    | `actionType` | Change type. Possible values: <ul><li><code>CREATE</code></li><li><code>UPDATE</code></li><li><code>DELETE</code></li></ul> |
    | `changedBy` | Actor recorded on the change. |
    | `requestId` | Request identifier, when set. |
    | `ipAddress` | Caller IP address, when set. |
    | `userAgent` | Caller user agent, when set. |
    | `changedAt` | Change time, formatted `yyyy-MM-dd'T'HH:mm:ss`. |
    | `summary` | Change summary, when set. |
    | `fields` | Field changes. Each item has `field`, `old`, and `new`. |
    | `entitySnapshot` | Entity snapshot for a create. |
    | `pricingSummary` | Active pricing versions when the entity is a subscription plan. |
  </Tab>
</Tabs>
