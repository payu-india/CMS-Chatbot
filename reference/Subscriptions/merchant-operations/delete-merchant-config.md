---
title: Delete Merchant Config
excerpt: Delete a merchant notification config. A deleted config returns Merchant config deleted successfully.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to delete a merchant notification config. A successful delete returns HTTP 200 and the message Merchant config deleted successfully.

<Cards>
  <Card title="Method">
    DELETE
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
    curl -X DELETE "https://test.payu.in/subscription_service/api/v1/merchants/134220"
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants/134220"))
                .method("DELETE", HttpRequest.BodyPublishers.noBody());

            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/api/v1/merchants/134220"
    headers = {}
    response = requests.request("DELETE", url, headers=headers)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants/134220",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "DELETE",
      
      CURLOPT_HTTPHEADER => [

      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants/134220", {
      method: "DELETE",
      headers: {}
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Delete, "https://test.payu.in/subscription_service/api/v1/merchants/134220");


    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants/134220")
    request = Net::HTTP::Delete.new(uri)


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
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Merchant config deleted successfully",
      "traceId": "7f3c1a9e4b2d4c88"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A deleted config returns `1`. |
    | `message` | Human-readable result. A deleted config returns `Merchant config deleted successfully`. |
    | `traceId` | Trace identifier for this call. |
  </Tab>
</Tabs>
