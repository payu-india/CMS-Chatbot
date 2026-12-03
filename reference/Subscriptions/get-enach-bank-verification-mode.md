---
title: Get an eNACH Bank Verification Mode
excerpt: Return the verification modes for one eNACH bank activated for a merchant.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to check the verification modes of one eNACH bank before mandate registration.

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
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id={merchant_id}&bank_code={bank_code}` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id={merchant_id}&bank_code={bank_code}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
        curl -X GET "https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC"))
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

    response = requests.get("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC", headers={
        "Accept": "application/json"
    })
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC",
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
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC", {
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
    var response = await client.GetStringAsync("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC");
    Console.WriteLine(response);
    ```
    ```ruby
        require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/api/v1/enach/bank-supported-verification-modes?merchant_id=134220&bank_code=HDFC")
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
    | <RequiredStar param="bank_code" /> | `string` Query. Bank code to look up. |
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
      "message": "Verification mode fetched successfully",
      "data": {
        "bankCode": "HDFC",
        "bankName": "HDFC Bank",
        "netBankingSupported": true,
        "debitCardSupported": true,
        "aadhaarSupported": false
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A found bank returns `SUCCESS`. |
    | `code` | Error code. A found bank returns `null`. |
    | `message` | Human-readable result. A found bank returns `Verification mode fetched successfully`. |
    | `data` | The bank and its verification modes. Parameter descriptions are explained in the [`data` Object Parameters](https://docs.payu.in/reference/get-enach-bank-verification-mode#data-object-parameters) section. |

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

<Accordion title="No ENACH-enabled bank found for code: HDFC" icon="fa-bug">
  ```json Error Response
  {
    "status": "FAILED",
    "code": "BANK_NOT_FOUND",
    "message": "No ENACH-enabled bank found for code: HDFC",
    "data": null
  }
  ```


  **Reason:** This error occurs when `bank_code` is not an eNACH bank activated for `merchant_id`.

  **Recommended Fix:** Send a `bank_code` returned by the enabled-banks call for this merchant.
</Accordion>
