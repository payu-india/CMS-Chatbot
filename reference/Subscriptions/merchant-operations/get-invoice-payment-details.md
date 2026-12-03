---
title: Get Invoice Payment Details
excerpt: Fetch verify-payment style details for invoice transaction ids sent in the body.
updatedAt: 2026-12-03T04:00:00.000Z
hidden: true
---
Use this endpoint to fetch payment details for invoice transaction ids. When every requested id is found, status is 1 and msg reports how many transactions were fetched.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/invoice/payment-details
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/invoice/payment-details` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/invoice/payment-details` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl -X POST "https://test.payu.in/subscription_service/api/v1/invoice/payment-details" \
      -H "Content-Type: application/json" \
      -H "mid: 134220" \
      -d '{
      "txnId": [
        "txn_1001"
      ]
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
      "txnId": [
        "txn_1001"
      ]
    }
    """;
    HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/invoice/payment-details"))
                .method("POST", HttpRequest.BodyPublishers.ofString(body));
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

    url = "https://test.payu.in/subscription_service/api/v1/invoice/payment-details"
    headers = {
        "Content-Type": "application/json",
        "mid": "134220"
    }
    payload = '''{
      "txnId": [
        "txn_1001"
      ]
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/invoice/payment-details",
      CURLOPT_RETURNTRANSFER => true,
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => '{
      "txnId": [
        "txn_1001"
      ]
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
    const response = await fetch("https://test.payu.in/subscription_service/api/v1/invoice/payment-details", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "mid": "134220"
      },
      body: JSON.stringify({
      "txnId": [
        "txn_1001"
      ]
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/api/v1/invoice/payment-details");
    request.Headers.TryAddWithoutValidation("mid", "134220");
    request.Content = new StringContent("""{
      "txnId": [
        "txn_1001"
      ]
    }""", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/invoice/payment-details")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["mid"] = "134220"
    request.body = %q({
      "txnId": [
        "txn_1001"
      ]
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
    | `Info-Command` | `string` Header. Read by the controller and not required. |
    | <RequiredStar param="txnId" /> | `array of string` Transaction ids to look up. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": 1,
      "msg": "1 out of 1 Transactions Fetched Successfully",
      "transaction_details": {
        "txn_1001": {
          "mihpayid": "403993715524262603",
          "txnid": "txn_1001",
          "amt": "100.00",
          "productinfo": "Monthly streaming",
          "firstname": "Test",
          "mode": "CC",
          "card_no": "XXXXXXXXXXXX4242"
        }
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. `1` when at least one invoice is found. `0` when none of the ids are found. |
    | `msg` | Count message, such as `1 out of 1 Transactions Fetched Successfully`. |
    | `transaction_details` | Map of transaction id to payment details. Parameter descriptions are explained in the [`transaction_details` Object Parameters](https://docs.payu.in/reference/get-invoice-payment-details#transactiondetails-object-parameters) section. |

    ### `transaction_details` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `mihpayid` | PayU payment identifier. |
    | `txnid` | Transaction id from the request. |
    | `amt` | Amount, as a two-decimal string. |
    | `productinfo` | Product description. |
    | `firstname` | Customer first name. |
    | `mode` | Payment mode. |
    | `card_no` | Masked card number. |

    The payment object can also include `request_id`, `bank_ref_num`, `transaction_amount`, `additional_charges`, `bankcode`, `udf1`, `udf2`, `udf3`, `udf4`, `udf5`, `field2`, `field9`, `error_code`, `addedon`, `payment_source`, `card_type`, `error_Message`, `net_amount_debit`, `disc`, `PG_TYPE`, `status`, `unmappedstatus`, `Merchant_UTR`, `Settled_At`, `card_token`, and `offerAvailed`. Amount fields are strings with two decimal places.
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Invalid txnId: cannot be null or empty" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "msg": "Invalid txnId: cannot be null or empty"
  }
  ```

  **Reason:** This error occurs when `txnId` is missing or empty. The HTTP status is still 200.

  **Recommended Fix:** Send `txnId` as a non-empty list of transaction ids.
</Accordion>
