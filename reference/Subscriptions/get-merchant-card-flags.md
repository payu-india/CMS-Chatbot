---
title: Get Merchant Card Flags
excerpt: Read card, eNACH, and UPI flags for the merchant in the mid header.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to read merchant card flags. A successful read returns HTTP 200, the message Merchant card flags fetched successfully, and Cache-Control no-store.

<Cards>
  <Card title="Method">
    GET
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
    curl -X GET "https://test.payu.in/subscription_service/api/v1/merchants/flags" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/merchants/flags"))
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

    url = "https://test.payu.in/subscription_service/api/v1/merchants/flags"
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
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/merchants/flags",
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/merchants/flags", {
      method: "GET",
      headers: {
        "mid": "134220"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Get, "https://test.payu.in/subscription_service/api/v1/merchants/flags");
    request.Headers.TryAddWithoutValidation("mid", "134220");

    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/merchants/flags")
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
    | <RequiredStar param="mid" /> | `long` Header. Merchant ID. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "message": "Merchant card flags fetched successfully",
      "traceId": "7f3c1a9e4b2d4c88",
      "result": {
        "merchantId": 134220,
        "allowStandingInstruction": 1,
        "cards": {
          "si_api_enable": 1
        },
        "enach": {
          "enachActivated": 1
        },
        "upi": {
          "upiSiFlowEnabled": 1
        }
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful read returns `1`. |
    | `message` | Human-readable result. A fetched flag set returns `Merchant card flags fetched successfully`. |
    | `traceId` | Trace identifier for this call. |
    | `result` | Flag set. Parameter descriptions are explained in the [`result` Object Parameters](https://docs.payu.in/reference/get-merchant-card-flags#result-object-parameters) section. |

    ### `result` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `merchantId` | Merchant identifier. The request alias is `mid`. |
    | `allowStandingInstruction` | Standing instruction flag. The request alias is `allow_standing_instruction`. |
    | `cards` | Card flags. Parameter descriptions are explained in the [`cards` Object Parameters](https://docs.payu.in/reference/get-merchant-card-flags#cards-object-parameters) section. |
    | `enach` | eNACH flags. Parameter descriptions are explained in the [`enach` Object Parameters](https://docs.payu.in/reference/get-merchant-card-flags#enach-object-parameters) section. |
    | `upi` | UPI flags. Parameter descriptions are explained in the [`upi` Object Parameters](https://docs.payu.in/reference/get-merchant-card-flags#upi-object-parameters) section. |

    ### `cards` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `si_api_enable` | Whether the SI API is enabled for cards. The alias is `siApiEnable`. |

    ### `enach` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `enachActivated` | Whether eNACH is activated. |

    ### `upi` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `upiSiFlowEnabled` | Whether the UPI SI flow is enabled. The alias is `upi_si_flow_enabled`. |
  </Tab>
</Tabs>
