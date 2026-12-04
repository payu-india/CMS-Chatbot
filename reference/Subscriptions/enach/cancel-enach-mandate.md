---
title: Cancel eNACH Mandate
excerpt: Start cancellation of an eNACH mandate by UMRN. A new cancellation returns Mandate Cancel Initiated.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to cancel an eNACH mandate. A newly accepted cancellation returns status CANCEL_INITIATED and status code 4.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/enach/mandate/cancellation
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/enach/mandate/cancellation` |
| Production Environment | `https://info.payu.in/subscription_service/enach/mandate/cancellation` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/enach/mandate/cancellation" \
      -H "Content-Type: application/json" \
      -d '{
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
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
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/enach/mandate/cancellation"))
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

    url = "https://test.payu.in/subscription_service/enach/mandate/cancellation"
    headers = {
        "Content-Type": "application/json"
    }
    payload = '''{
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/enach/mandate/cancellation",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => '{
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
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
    const response = await fetch("https://test.payu.in/subscription_service/enach/mandate/cancellation", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/enach/mandate/cancellation");

    request.Content = new StringContent("""{
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/enach/mandate/cancellation")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request.body = %q({
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY",
      "cancelNotifyUrl": "https://example.com/cancel"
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
    | <RequiredStar param="umrn" /> | `string` UMRN of the mandate to cancel. |
    | <RequiredStar param="merchantAccessKey" /> | `string` Merchant access key. |
    | <RequiredStar param="cancelNotifyUrl" /> | `string` URL that receives the cancellation update. |
    | `destinationBankIfscCode` | `string` Destination bank IFSC. The stored customer IFSC is used when this is omitted. |
    | `hash` | `string` Optional request hash. This request class does not define the hash string. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "statusCode": "4",
      "status": "CANCEL_INITIATED",
      "responseMessage": "Mandate Cancel Initiated",
      "umrn": "YOUR_UMRN",
      "merchantAccessKey": "YOUR_ACCESS_KEY"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `statusCode` | Cancellation status code. A cancellation that is started returns `4`. |
    | `status` | Cancellation status. A cancellation that is started returns `CANCEL_INITIATED`. |
    | `responseMessage` | Result text. A new cancellation returns `Mandate Cancel Initiated`. A cancellation that was already started returns `Cancellation already initiated`. |
    | `umrn` | UMRN from the request. |
    | `sponsorBankIfscCode` | Sponsor bank IFSC. |
    | `destinationBankIfscCode` | Destination bank IFSC. |
    | `merchantAccessKey` | Merchant access key from the request. |
    | `hash` | HMAC-SHA512 hex of `statusCode&&status&&umrn&&merchantAccessKey`, signed with the merchant secret. Omitted when the secret is unavailable. |
    | `description` | Extra description, when set. |
    | `moreInfo` | Extra information, when set. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Error while creating hash. Please inquire for the transaction" icon="fa-bug">
  ```json Error Response
  {
    "statusCode": "4",
    "status": "CANCEL_INITIATED",
    "responseMessage": "Error while creating hash. Please inquire for the transaction",
    "umrn": "YOUR_UMRN",
    "merchantAccessKey": "YOUR_ACCESS_KEY"
  }
  ```

  **Reason:** This response is returned when the merchant has a secret and the response hash cannot be built.

  **Recommended Fix:** Confirm the merchant secret is available, then inquire on the mandate.
</Accordion>
