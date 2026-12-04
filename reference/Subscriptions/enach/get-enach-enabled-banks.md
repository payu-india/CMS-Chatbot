---
title: Get eNACH Enabled Banks
excerpt: List the eNACH banks activated for a merchant and the verification modes each bank supports.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to list the eNACH banks activated for a merchant.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/enach/bank-supported-verification-modes
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                      |
| :--------------------- | :------------------------------------------- |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id={merchant_id}` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id={merchant_id}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
        curl -X GET "https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220" \
    -H "Accept: application/json"
    ```
    ```java
        import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class SubscriptionRequest {
        public static void main(String[] args) throws Exception {
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220"))
                .GET()
                .header("Accept", "application/json")
                .build();
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
        import requests

    response = requests.get("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220", headers={
        "Accept": "application/json"
    })
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220",
        CURLOPT_CUSTOMREQUEST => "GET",
        CURLOPT_HTTPHEADER => [
        "Accept: application/json",
        ],
        CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220", {
      method: "GET",
      headers: {
        "Accept": "application/json"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
        using var client = new HttpClient();
    client.DefaultRequestHeaders.Add("Accept", "application/json");
    var response = await client.GetStringAsync("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220");
    Console.WriteLine(response);
    ```
    ```ruby
        require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220")
    request = Net::HTTP::Get.new(uri)
    request["Accept"] = "application/json"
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
    | <RequiredStar param="merchant_id" /> | `integer` Query. Merchant ID. Must be a positive number. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "SUCCESS",
      "code": null,
      "message": "ENACH-enabled banks fetched successfully",
      "data": [
        {
          "bankCode": "HDFC",
          "bankName": "HDFC Bank",
          "netBankingSupported": true,
          "debitCardSupported": true,
          "aadhaarSupported": false
        }
      ]
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful list returns `SUCCESS`. |
    | `code` | Error code. A successful list returns `null`. |
    | `message` | Human-readable result. A successful list returns `ENACH-enabled banks fetched successfully`. |
    | `data` | `array of objects` Banks activated for the merchant. Parameter descriptions are explained in the [`data` Object Parameters](https://docs.payu.in/reference/get-enach-enabled-banks#data-object-parameters) section. |

    ### `data` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `bankCode` | Bank code used for eNACH registration. |
    | `bankName` | Bank name. |
    | `netBankingSupported` | Whether the bank supports Net Banking verification. |
    | `debitCardSupported` | Whether the bank supports debit card verification. |
    | `aadhaarSupported` | Whether the bank supports Aadhaar verification. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="merchant_id is missing" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Required request parameter 'merchant_id' is missing",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when `merchant_id` is not included in the query string.

  **Recommended Fix:** Add a positive `merchant_id` query parameter and retry.
</Accordion>
