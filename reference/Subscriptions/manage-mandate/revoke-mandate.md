---
title: Revoke Mandate
excerpt: Cancel a card mandate. A successful card revoke returns Mandate Revoked Successfully.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to revoke a mandate for the merchant key you send. A successful card revoke returns HTTP 200.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/v1/mandate/revoke
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/v1/mandate/revoke` |
| Production Environment | `https://info.payu.in/subscription_service/v1/mandate/revoke` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/v1/mandate/revoke" \
      -H "Content-Type: application/x-www-form-urlencoded" \
      --form 'key=YOUR_KEY' \
      --form 'command=mandate_revoke' \
      --form 'hash=YOUR_HASH' \
      --form 'var1={"authPayuId":403993715524262603,"requestId":"req_1001"}'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            String body = "key=YOUR_KEY&command=mandate_revoke&hash=YOUR_HASH&var1=%7B%22authPayuId%22%3A403993715524262603%2C%22requestId%22%3A%22req_1001%22%7D";
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/v1/mandate/revoke"))
                .method("POST", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/x-www-form-urlencoded");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    url = "https://test.payu.in/subscription_service/v1/mandate/revoke"
    headers = {
        "Content-Type": "application/x-www-form-urlencoded"
    }
    data = {
      "key": "YOUR_KEY",
      "command": "mandate_revoke",
      "hash": "YOUR_HASH",
      "var1": "{\"authPayuId\":403993715524262603,\"requestId\":\"req_1001\"}"
    }
    response = requests.request("POST", url, headers=headers, data=data)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/v1/mandate/revoke",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "key=YOUR_KEY&command=mandate_revoke&hash=YOUR_HASH&var1=%7B%22authPayuId%22%3A403993715524262603%2C%22requestId%22%3A%22req_1001%22%7D",
      CURLOPT_HTTPHEADER => [
        "Content-Type: application/x-www-form-urlencoded"
      ],
    ]);
    $response = curl_exec($curl);
    curl_close($curl);
    echo $response;
    ```
    ```nodejs
    const response = await fetch("https://test.payu.in/subscription_service/v1/mandate/revoke", {
      method: "POST",
      headers: {
        "Content-Type": "application/x-www-form-urlencoded"
      },
      body: new URLSearchParams({"key": "YOUR_KEY", "command": "mandate_revoke", "hash": "YOUR_HASH", "var1": "{\"authPayuId\":403993715524262603,\"requestId\":\"req_1001\"}"})
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/v1/mandate/revoke");

    request.Content = new StringContent("key=YOUR_KEY&command=mandate_revoke&hash=YOUR_HASH&var1=%7B%22authPayuId%22%3A403993715524262603%2C%22requestId%22%3A%22req_1001%22%7D", System.Text.Encoding.UTF8, "application/x-www-form-urlencoded");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/v1/mandate/revoke")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/x-www-form-urlencoded"
    request.body = "key=YOUR_KEY&command=mandate_revoke&hash=YOUR_HASH&var1=%7B%22authPayuId%22%3A403993715524262603%2C%22requestId%22%3A%22req_1001%22%7D"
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
    | <RequiredStar param="key" /> | `string` Merchant key. |
    | <RequiredStar param="command" /> | `string` Required form field. The controller does not match this value to a fixed command. |
    | <RequiredStar param="var1" /> | `string` JSON object with the mandate to revoke. See the [`var1` Object Parameters](https://docs.payu.in/reference/revoke-mandate#var1-object-parameters) section. |
    | <RequiredStar param="hash" /> | `string` sha512(key|command|var1|SALT). Send the hex digest. The revoke service receives this value and does not publish a second formula. |

    ### `var1` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | <RequiredStar param="authPayuId" /> | `long` PayU identifier of the mandate. |
    | `requestId` | `string` Merchant request identifier. |
    | `tavv` | `string` Token authentication verification value when the card flow requires it. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Mandate Revoked Successfully",
      "action": "MANDATE_REVOKE"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A revoked card mandate returns `1`. |
    | `message` | Human-readable result. A revoked card mandate returns `Mandate Revoked Successfully`. |
    | `action` | Action recorded for this call. A card revoke returns `MANDATE_REVOKE`. |
    | `Message` | eNACH revoke text. Present only on the eNACH response, under a capital M. |
    | `authpayuid` | eNACH revoke echo of the auth PayU id. |
    | `details` | eNACH object. When present, `details.mandateStatus` is the mandate status. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Something went wrong" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Something went wrong",
    "action": "MANDATE_REVOKE"
  }
  ```

  **Reason:** This error occurs when the service throws an unexpected exception.

  **Recommended Fix:** Retry the request. If it persists, contact PayU support with the `authPayuId`.
</Accordion>
