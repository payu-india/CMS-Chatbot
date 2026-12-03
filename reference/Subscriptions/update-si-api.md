---
title: Update a Standing Instruction Token
excerpt: Update the network or issuer token on an active card standing instruction when PayU is not the token requestor. Success and failure are both returned as HTTP 200.
updatedAt: 2026-12-02T14:15:00.000Z
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Use this endpoint to update the token on a card standing instruction. A RuPay token returns status 1 and the message "update_SI is not supported for RUPAY".

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/v1/mandate/update-token-details
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                      |
| :--------------------- | :------------------------------------------- |
| Test Environment       | `https://test.payu.in/subscription_service/v1/mandate/update-token-details` |
| Production Environment | `https://info.payu.in/subscription_service/v1/mandate/update-token-details` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/v1/mandate/update-token-details" \
    --form 'key=smsplus' \
    --form 'command=update_SI' \
    --form 'var1={"requestId":"req_20261202_001","authPayuId":"403993715532527858","token":{"type":"network","number":"TKN4111111111111111","expiryMonth":"12","expiryYear":"2028","tsp":"001"}}' \
    --form 'hash=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef'
    ```
    ```java
    import java.net.URI;
    import java.net.URLEncoder;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.nio.charset.StandardCharsets;
    import java.util.LinkedHashMap;
    import java.util.Map;
    import java.util.stream.Collectors;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            Map<String, String> form = new LinkedHashMap<>();
            form.put("key", "smsplus");
            form.put("command", "update_SI");
            form.put("var1", "{\"requestId\":\"req_20261202_001\",\"authPayuId\":\"403993715532527858\",\"token\":{\"type\":\"network\",\"number\":\"TKN4111111111111111\",\"expiryMonth\":\"12\",\"expiryYear\":\"2028\",\"tsp\":\"001\"}}");
            form.put("hash", "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef");
            String body = form.entrySet().stream()
                .map(entry -> URLEncoder.encode(entry.getKey(), StandardCharsets.UTF_8)
                    + "=" + URLEncoder.encode(entry.getValue(), StandardCharsets.UTF_8))
                .collect(Collectors.joining("&"));
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/v1/mandate/update-token-details"))
                .header("Content-Type", "application/x-www-form-urlencoded")
                .POST(HttpRequest.BodyPublishers.ofString(body))
                .build();
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
    import requests

    response = requests.post("https://test.payu.in/subscription_service/v1/mandate/update-token-details", data={
        "key": "smsplus",
        "command": "update_SI",
        "var1": "{\"requestId\":\"req_20261202_001\",\"authPayuId\":\"403993715532527858\",\"token\":{\"type\":\"network\",\"number\":\"TKN4111111111111111\",\"expiryMonth\":\"12\",\"expiryYear\":\"2028\",\"tsp\":\"001\"}}",
        "hash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    })
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/v1/mandate/update-token-details",
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => [
        'key' => 'smsplus',
        'command' => 'update_SI',
        'var1' => '{"requestId":"req_20261202_001","authPayuId":"403993715532527858","token":{"type":"network","number":"TKN4111111111111111","expiryMonth":"12","expiryYear":"2028","tsp":"001"}}',
        'hash' => '0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
        ],
        CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const body = new URLSearchParams([
        ["key", "smsplus"],
        ["command", "update_SI"],
        ["var1", "{\"requestId\":\"req_20261202_001\",\"authPayuId\":\"403993715532527858\",\"token\":{\"type\":\"network\",\"number\":\"TKN4111111111111111\",\"expiryMonth\":\"12\",\"expiryYear\":\"2028\",\"tsp\":\"001\"}}"],
        ["hash", "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"]
    ]);
    const response = await fetch("https://test.payu.in/subscription_service/v1/mandate/update-token-details", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var form = new FormUrlEncodedContent(new Dictionary<string, string> {
        { "key", "smsplus" },
        { "command", "update_SI" },
        { "var1", "{\"requestId\":\"req_20261202_001\",\"authPayuId\":\"403993715532527858\",\"token\":{\"type\":\"network\",\"number\":\"TKN4111111111111111\",\"expiryMonth\":\"12\",\"expiryYear\":\"2028\",\"tsp\":\"001\"}}" },
        { "hash", "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef" },
    });
    var response = await client.PostAsync("https://test.payu.in/subscription_service/v1/mandate/update-token-details", form);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/v1/mandate/update-token-details")
    request = Net::HTTP::Post.new(uri)
    request.set_form_data({
      "key" => "smsplus",
      "command" => "update_SI",
      "var1" => "{\"requestId\":\"req_20261202_001\",\"authPayuId\":\"403993715532527858\",\"token\":{\"type\":\"network\",\"number\":\"TKN4111111111111111\",\"expiryMonth\":\"12\",\"expiryYear\":\"2028\",\"tsp\":\"001\"}}",
      "hash" => "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    })
    response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) { |http| http.request(request) }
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
    | <RequiredStar param="key" /> | `varchar` Merchant key provided by PayU. |
    | <RequiredStar param="command" /> | `varchar` Command name for this call. Use `update_SI`. |
    | <RequiredStar param="hash" /> | `varchar` SHA-512 hash of the request. Calculated using: `hash = sha512(key\|command\|var1\|SALT)` |
    | <RequiredStar param="var1" /> | `JSON` Token update payload. Parameter descriptions are explained in the [`var1` Object Parameters](https://docs.payu.in/reference/update-si-api#var1-object-parameters) section. |

    ### `var1` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | <RequiredStar param="requestId" /> | `string` Unique request ID generated by the merchant. |
    | <RequiredStar param="authPayuId" /> | `string` Registration transaction ID (`mihpayid`) of the standing instruction. |
    | `action` | `string` Omit this field to update the token. Set `UPDATE_TOKEN_EXPIRY` to update only the expiry. Any other value is rejected. |
    | <RequiredStar param="token" /> | `JSON` Network or issuer token. Parameter descriptions are explained in the [`token` Object Parameters](https://docs.payu.in/reference/update-si-api#token-object-parameters) section. |

    ### `token` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | <RequiredStar param="type" /> | `string` Token type. Possible values: <ul><li><code>network</code></li><li><code>issuer</code></li></ul> |
    | <RequiredStar param="number" /> | `string` Token number. |
    | <RequiredStar param="expiryMonth" /> | `string` Token expiry month. `expiry_month` is accepted as an alias. |
    | <RequiredStar param="expiryYear" /> | `string` Token expiry year. `expiry_year` is accepted as an alias. |
    | <RequiredStar param="tsp" /> | `string` Token service provider code. Possible values: <ul><li><code>001</code> for VISA</li><li><code>002</code> for Mastercard</li><li><code>003</code> for AMEX</li></ul> |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "authPayuId": "403993715532527858",
      "message": "success"
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | `1` when the token is updated. `0` when the update fails. A RuPay token also returns `1`. |
    | `authPayuId` | Registration transaction ID from the request. |
    | `message` | Result text. A successful update returns `success`. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios. These responses are HTTP 200 with `status` 0.

<Accordion title="Invalid Data." icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "authPayuId": null,
    "message": "Invalid Data."
  }
  ```


  **Reason:** This error occurs when `var1` is blank or is not valid JSON.

  **Recommended Fix:** Send `var1` as a JSON object with `requestId`, `authPayuId`, and `token`.
</Accordion>

<Accordion title="authPayuId is mandatory" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "authPayuId": null,
    "message": "authPayuId is mandatory"
  }
  ```


  **Reason:** This error occurs when `authPayuId` is missing from `var1`.

  **Recommended Fix:** Include `authPayuId` in `var1` and retry.
</Accordion>

<Accordion title="token is mandatory" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "authPayuId": "403993715532527858",
    "message": "token is mandatory"
  }
  ```


  **Reason:** This error occurs when `var1.token` is missing.

  **Recommended Fix:** Include the `token` object with type, number, expiry, and tsp.
</Accordion>

<Accordion title="Mandate not found." icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "authPayuId": "403993715532527858",
    "message": "Mandate not found."
  }
  ```


  **Reason:** This error occurs when `authPayuId` does not match a standing instruction for this merchant.

  **Recommended Fix:** Send the `authPayuId` from the registration response for this merchant key.
</Accordion>

<Accordion title="Mandate not eligible for token update." icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "authPayuId": "403993715532527858",
    "message": "Mandate not eligible for token update."
  }
  ```


  **Reason:** This error occurs when the standing instruction hub type cannot be updated with this call.

  **Recommended Fix:** Confirm the mandate is an eligible card standing instruction before calling this endpoint.
</Accordion>
