---
title: List Subscription Plans
excerpt: List subscription plans for the merchant in the MId header, with optional filters for status, type, billing frequency, and page.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to list subscription plans for a merchant. Filters, sort, and page size are optional.

<Cards>
  <Card title="Method">
    GET
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/plans
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                      |
| :--------------------- | :------------------------------------------- |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/plans` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/plans` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
        curl -X GET "https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10"))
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

    response = requests.get("https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10", headers={
        "MId": "134220",
        "Accept": "application/json"
    })
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10",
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
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10", {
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
    var response = await client.GetStringAsync("https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10");
    Console.WriteLine(response);
    ```
    ```ruby
        require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans?status=ACTIVE&planType=RECURRING&page=1&perPage=10")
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
    | `status` | `string` Query. Comma-separated plan statuses. Possible values: <ul><li><code>ACTIVE</code></li><li><code>INACTIVE</code></li><li><code>DRAFT</code></li><li><code>ARCHIVED</code></li></ul> |
    | `planType` | `string` Query. Plan type. Possible values: <ul><li><code>RECURRING</code></li><li><code>ONE_TIME</code></li><li><code>HYBRID</code></li></ul> |
    | `frequency` | `string` Query. Billing frequency. Possible values: <ul><li><code>DAILY</code></li><li><code>WEEKLY</code></li><li><code>MONTHLY</code></li><li><code>YEARLY</code></li></ul> |
    | `search` | `string` Query. Text matched against the plan name and description. |
    | `sortBy` | `string` Query. Sort field. Defaults to `addedOn`. Possible values: <ul><li><code>planId</code></li><li><code>planName</code></li><li><code>planStatus</code></li><li><code>planType</code></li><li><code>addedOn</code></li><li><code>updatedOn</code></li></ul> |
    | `sortOrder` | `string` Query. `asc` or `desc`. Defaults to `desc`. |
    | `pricingVersion` | `string` Query. `all` returns every pricing version. Any other value, including the default `active`, returns the active version. |
    | `page` | `integer` Query. Page number, starting at `1`. Defaults to `1`. |
    | `perPage` | `integer` Query. Page size. Defaults to `10` and is capped at `100`. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "Success",
      "message": "All dashboard data retrieved successfully.",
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
      ],
      "customParameters": {
        "totalPages": 1,
        "currentPage": 1,
        "totalItems": 1,
        "pageSize": 10,
        "hasNext": false,
        "hasPrevious": false
      }
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A successful list returns `Success`. |
    | `message` | Human-readable result. A successful list returns `All dashboard data retrieved successfully.` |
    | `allData` | `array of objects` Plans on this page. Parameter descriptions are explained in the [`allData` Object Parameters](https://docs.payu.in/reference/list-subscription-plans#alldata-object-parameters) section. |
    | `customParameters` | Page counters. Parameter descriptions are explained in the [`customParameters` Object Parameters](https://docs.payu.in/reference/list-subscription-plans#customparameters-object-parameters) section. |

    ### `allData` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `plan` | One plan row. Parameter descriptions are explained in the [`plan` Object Parameters](https://docs.payu.in/reference/list-subscription-plans#plan-object-parameters) section. |
    | `pricing` | Pricing included for that plan. Parameter descriptions are explained in the [`pricing` Object Parameters](https://docs.payu.in/reference/list-subscription-plans#pricing-object-parameters) section. |

    ### `plan` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `planId` | PayU identifier of the plan. |
    | `merchantPlanId` | Merchant-side identifier of the plan. |
    | `planName` | Plan name. |
    | `description` | Plan description. |
    | `planType` | Plan type. |
    | `status` | Plan status. |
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

    ### `customParameters` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `totalPages` | Number of pages for the current filter. |
    | `currentPage` | Page number returned in this response. |
    | `totalItems` | Number of plans that match the filter. |
    | `pageSize` | Page size applied to this response. |
    | `hasNext` | Whether another page exists after this one. |
    | `hasPrevious` | Whether a page exists before this one. |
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

<Accordion title="Invalid sortBy value" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Invalid sortBy value: 'createdAt'. Allowed values: [planId, planName, planStatus, planType, addedOn, updatedOn]",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when `sortBy` is not one of the allowed fields.

  **Recommended Fix:** Set `sortBy` to `planId`, `planName`, `planStatus`, `planType`, `addedOn`, or `updatedOn`.
</Accordion>
