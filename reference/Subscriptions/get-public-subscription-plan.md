---
title: Get a Public Subscription Plan
excerpt: Retrieve an active subscription plan and its active pricing for the merchant in the MId header.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to fetch an active subscription plan for public display. Only plans in `ACTIVE` status are returned, and only the active pricing version is included.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/plans/public/{planId}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                      |
| :--------------------- | :------------------------------------------- |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/plans/public/{planId}` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/plans/public/{planId}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
        curl -X GET "https://test.payu.in/subscription_service/api/v1/plans/public/4821" \
    -H "MId: 134220" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans/public/4821"))
                .GET()
                .header("MId", "134220")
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

    response = requests.get("https://test.payu.in/subscription_service/api/v1/plans/public/4821", headers={
        "MId": "134220",
        "Accept": "application/json"
    })
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans/public/4821",
        CURLOPT_CUSTOMREQUEST => "GET",
        CURLOPT_HTTPHEADER => [
        "MId: 134220",
        "Accept: application/json",
        ],
        CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans/public/4821", {
      method: "GET",
      headers: {
        "MId": "134220",
        "Accept": "application/json"
      }
    });
    console.log(await response.text());
    ```
    ```csharp
        using var client = new HttpClient();
    client.DefaultRequestHeaders.Add("MId", "134220");
    client.DefaultRequestHeaders.Add("Accept", "application/json");
    var response = await client.GetStringAsync("https://test.payu.in/subscription_service/api/v1/plans/public/4821");
    Console.WriteLine(response);
    ```
    ```ruby
        require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans/public/4821")
    request = Net::HTTP::Get.new(uri)
    request["MId"] = "134220"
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
    | <RequiredStar param="MId" /> | `string` Header. Merchant ID. The service reads `MId` first and uses `mid` when `MId` is absent. |
    | `mid` | `string` Header. Alternate merchant ID used only when `MId` is absent. |
    | <RequiredStar param="planId" /> | `integer` Path. PayU identifier of the plan. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "Success",
      "message": "Public Subscription plan fetched successfully.",
      "allData": [
        {
          "plan": {
            "planId": 4821,
            "merchantPlanId": "plan_monthly_199",
            "planName": "Monthly streaming",
            "description": "Billed every month",
            "planType": "RECURRING",
            "status": "ACTIVE",
            "currency": "INR",
            "notes": "Introductory plan",
            "addedOn": "2026-12-02T10:15:00",
            "updatedOn": "2026-12-02T10:15:00",
            "createdBy": "134220"
          },
          "pricing": {
            "priceId": "1",
            "planId": "4821",
            "versionNumber": 1,
            "billingFrequency": "MONTHLY",
            "setupAmount": 499.0,
            "autopayLimit": 499.0,
            "upfrontAmount": 0.0,
            "billingInterval": 1,
            "freeTrialDays": 0,
            "isActiveVersion": "true",
            "addedOn": "2026-12-02T10:15:00",
            "createdBy": "134220"
          }
        }
      ]
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A found active plan returns `Success`. |
    | `message` | Human-readable result. A found plan returns `Public Subscription plan fetched successfully.` |
    | `allData` | `array of objects` Matching plans. Parameter descriptions are explained in the [`allData` Object Parameters](https://docs.payu.in/reference/get-public-subscription-plan#alldata-object-parameters) section. |

    ### `allData` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `plan` | The plan row. Parameter descriptions are explained in the [`plan` Object Parameters](https://docs.payu.in/reference/get-public-subscription-plan#plan-object-parameters) section. |
    | `pricing` | The active pricing version. Parameter descriptions are explained in the [`pricing` Object Parameters](https://docs.payu.in/reference/get-public-subscription-plan#pricing-object-parameters) section. |

    ### `plan` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `planId` | PayU identifier of the plan. |
    | `merchantPlanId` | Merchant-side identifier of the plan. |
    | `planName` | Plan name. |
    | `description` | Plan description. |
    | `planType` | Plan type. |
    | `status` | Plan status. This route only returns `ACTIVE` plans. |
    | `currency` | Three-letter currency code. |
    | `notes` | Notes stored on the plan. |
    | `addedOn` | Time the plan was created. |
    | `updatedOn` | Time the plan was last updated. |
    | `createdBy` | Merchant ID recorded as the creator. |

    ### `pricing` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `priceId` | Identifier of this pricing version. |
    | `planId` | Plan this pricing belongs to. |
    | `versionNumber` | Pricing version number. |
    | `billingFrequency` | Billing frequency. |
    | `setupAmount` | Mandate amount. |
    | `autopayLimit` | Maximum autopay amount. |
    | `upfrontAmount` | Amount collected up front. |
    | `billingInterval` | Number of billing periods between charges. |
    | `freeTrialDays` | Free-trial length in days. |
    | `isActiveVersion` | Whether this pricing version is the active one. |
    | `addedOn` | Time this pricing version was created. |
    | `createdBy` | Merchant ID recorded on the pricing version. |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Merchant ID is required in headers" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Merchant ID is required in headers",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when both the `MId` and `mid` headers are missing.

  **Recommended Fix:** Send the merchant ID in the `MId` header and retry.
</Accordion>
