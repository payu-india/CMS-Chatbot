---
title: Update Merchant Card Flags
excerpt: Update card, eNACH, or UPI flags for the merchant in the mid header.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to update merchant card flags. A successful update returns HTTP 200 and the message Merchant card flags updated successfully.

<Cards>
  <Card title="Method">
    PATCH
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/merchants/flags
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/merchants/flags` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/merchants/flags` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X PATCH "https://test.payu.in/subscription_service/api/v1/merchants/flags" \
      -H "Content-Type: application/json" \
      -H "mid: 134220" \
      -d '{
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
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
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants/flags"))
                .method("PATCH", HttpRequest.BodyPublishers.ofString(body));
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

    url = "https://test.payu.in/subscription_service/api/v1/merchants/flags"
    headers = {
        "Content-Type": "application/json",
        "mid": "134220"
    }
    payload = '''{
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
    }'''
    response = requests.request("PATCH", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants/flags",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "PATCH",
      CURLOPT_POSTFIELDS => '{
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants/flags", {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
        "mid": "134220"
      },
      body: JSON.stringify({
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Patch, "https://test.payu.in/subscription_service/api/v1/merchants/flags");
    request.Headers.TryAddWithoutValidation("mid", "134220");
    request.Content = new StringContent("""{
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants/flags")
    request = Net::HTTP::Patch.new(uri)
    request["Content-Type"] = "application/json"
    request["mid"] = "134220"
    request.body = %q({
      "merchantId": 134220,
      "cards": {
        "si_api_enable": 1
      }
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
    | <RequiredStar param="mid" /> | `long` Header. Merchant ID. |
    | `merchantId` | `long` Merchant identifier in the body. The alias is `mid`. |
    | `allowStandingInstruction` | `integer` Standing instruction flag. The alias is `allow_standing_instruction`. |
    | `cards` | `JSON` Card flags. `si_api_enable` is the SI API flag. |
    | `enach` | `JSON` eNACH flags. `enachActivated` enables eNACH. |
    | `upi` | `JSON` UPI flags. `upiSiFlowEnabled` enables the UPI SI flow. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Merchant card flags updated successfully",
      "traceId": "7f3c1a9e4b2d4c88",
      "result": {
        "merchantId": 134220,
        "updatedKeys": [
          "si_api_enable"
        ],
        "responsePayload": {
          "merchantId": 134220,
          "cards": {
            "si_api_enable": 1
          }
        }
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful update returns `1`. |
    | `message` | Human-readable result. An updated flag set returns `Merchant card flags updated successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Update result. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/update-merchant-card-flags#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. |
    | `updatedKeys` | Flag keys the service updated. |
    | `responsePayload` | Flags after the update. Parameter descriptions are explained in the [`responsePayload` Object Parameters](https://docs.payu.in/reference/update-merchant-card-flags#responsepayload-object-parameters) section. |
    | `errors` | Per-flag errors. Each item has `key`, `action`, and `message`. |

    ### `responsePayload` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. |
    | `cards` | Card flags after the update. |

    ### `cards` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `si_api_enable` | Whether the SI API is enabled for cards. |
  </Tab>
</Tabs>
