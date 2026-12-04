---
title: Get Plan Audit History
excerpt: List revision history for a subscription entity such as a plan.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to list audit revisions for a subscription entity. The path is `/api/v1/plans/audit`.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/plans/audit
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/plans/audit` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/plans/audit` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X GET "https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821"))
                .method("GET", HttpRequest.BodyPublishers.noBody());

            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821"
    headers = {}
    response = requests.request("GET", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821",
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821", {
      method: "GET",
      headers: {}
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821");


    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans/audit?entity=SubscriptionPlan&id=4821")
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
    | <RequiredStar param="entity" /> | `string` Query. Entity class name, such as `SubscriptionPlan` or `Subscription`. |
    | <RequiredStar param="id" /> | `long` Query. Identifier of the entity. |
    | `version` | `long` Query. Revision to return. Omit it to return the history. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    [
      {
        "entity": {
          "planId": 4821
        },
        "actionType": "CREATE",
        "revisionId": 1,
        "changedBy": "134220",
        "revisionTimestamp": "2026-12-03T09:00:00"
      }
    ]
    ```

  </Tab>

  <Tab title="Parameters and Description">
    The response is a list of revisions.

    ### `revision` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `entity` | Stored entity at that revision. |
    | `actionType` | Revision action. |
    | `revisionId` | Revision identifier. |
    | `changedBy` | Actor recorded on the revision. |
    | `revisionTimestamp` | Revision time, formatted `yyyy-MM-dd'T'HH:mm:ss`. |

    ### `entity` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `planId` | Identifier of the audited plan in this sample. The object is the stored entity and its fields follow that entity. |
  </Tab>
</Tabs>
