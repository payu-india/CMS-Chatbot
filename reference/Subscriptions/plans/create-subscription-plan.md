---
title: Create a Subscription Plan
excerpt: >-
  Create a subscription plan and its first pricing version for the merchant
  identified by the MId header. A successful call returns HTTP 201.
hidden: true
updatedAt: '2026-12-02T14:15:00.000Z'
---
Use this endpoint to create a subscription plan and its first pricing version. A successful call returns HTTP 201.

<Cards>
  <Card title="Method">
    POST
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
    curl -X POST "https://test.payu.in/subscription_service/api/v1/plans" \
    -H "Content-Type: application/json" \
    -H "MId: 134220" \
    -d '{
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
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
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
      }
    }
    """;
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans"))
                .method("POST", HttpRequest.BodyPublishers.ofString(body));
                requestBuilder.header("Content-Type", "application/json");
                requestBuilder.header("MId", "134220");
            HttpResponse<String> response = HttpClient.newHttpClient()
                .send(requestBuilder.build(), HttpResponse.BodyHandlers.ofString());
            System.out.println(response.body());
        }
    }
    ```
    ```python
        import requests

    url = "https://test.payu.in/subscription_service/api/v1/plans"
    headers = {
        "Content-Type": "application/json",
        "MId": "134220"
    }
    payload = '''{
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
      }
    }'''
    response = requests.request("POST", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans",
        CURLOPT_CUSTOMREQUEST => "POST",
        CURLOPT_POSTFIELDS => '{
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
      }
    }',
        CURLOPT_HTTPHEADER => [
        "Content-Type: application/json",
        "MId: 134220",
        ],
        CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans", {
      method: "POST",
      headers: {
          "Content-Type": "application/json",
          "MId": "134220"
      },
      body: `{
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
      }
    }`
    });
    console.log(await response.text());
    ```
    ```csharp
        using System.Net.Http;
    using System.Text;

    var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test.payu.in/subscription_service/api/v1/plans");
            request.Headers.Add("Content-Type", "application/json");
            request.Headers.Add("MId", "134220");
    request.Content = new StringContent("""{
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
      }
    }""", Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
        require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["MId"] = "134220"
    request.body = %q({
      "merchantPlanId": "plan_monthly_199",
      "planName": "Monthly streaming",
      "description": "Billed every month",
      "planType": "RECURRING",
      "currency": "INR",
      "notes": "Introductory plan",
      "pricing": {
        "billingFrequency": "MONTHLY",
        "setupAmount": 499.00,
        "autopayLimit": 499.00,
        "upfrontAmount": 0.00,
        "billingInterval": 1,
        "freeTrialDays": 0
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

    | **Parameter**                        | **Description**                                                                                                                                                                                             |
    | :----------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="MId" />         | `string` Header. Merchant ID. The service reads `MId` first and uses `mid` when `MId` is absent.                                                                                                            |
    | `mid`                                | `string` Header. Alternate merchant ID used only when `MId` is absent.                                                                                                                                      |
    | `merchantPlanId`                     | `string` Merchant-side identifier for the plan.                                                                                                                                                             |
    | <RequiredStar param="planName" />    | `string` Plan name, from 4 to 100 characters.                                                                                                                                                               |
    | <RequiredStar param="description" /> | `string` Description of the plan.                                                                                                                                                                           |
    | <RequiredStar param="planType" />    | `string` Plan type. Possible values: <ul><li><code>RECURRING</code></li><li><code>ONE_TIME</code></li><li><code>HYBRID</code></li></ul>                                                                     |
    | `currency`                           | `string` Three-letter currency code. Defaults to `INR` when omitted.                                                                                                                                        |
    | `notes`                              | `string` Free-text notes for the plan.                                                                                                                                                                      |
    | `planStatus`                         | `string` Plan status. Possible values: <ul><li><code>DRAFT</code></li><li><code>ACTIVE</code></li><li><code>INACTIVE</code></li><li><code>ARCHIVED</code></li></ul>                                         |
    | <RequiredStar param="pricing" />     | `JSON` Pricing for the first version. Parameter descriptions are explained in the [`pricing` Object Parameters](https://docs.payu.in/reference/create-subscription-plan#pricing-object-parameters) section. |

    ### `pricing` Object

    | **Parameter**                             | **Description**                                                                                                                                                                                                                    |
    | :---------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="billingFrequency" /> | `string` How often the plan bills. Possible values: <ul><li><code>DAILY</code></li><li><code>WEEKLY</code></li><li><code>MONTHLY</code></li><li><code>ONCE</code></li><li><code>YEARLY</code></li><li><code>ADHOC</code></li></ul> |
    | `setupAmount`                             | `float` Mandate amount. Zero or greater.                                                                                                                                                                                           |
    | <RequiredStar param="autopayLimit" />     | `float` Maximum autopay amount.                                                                                                                                                                                                    |
    | `upfrontAmount`                           | `float` Amount collected up front. Zero or greater.                                                                                                                                                                                |
    | `billingInterval`                         | `integer` Whole number of billing periods, from 0 upward.                                                                                                                                                                          |
    | `freeTrialDays`                           | `integer` Free-trial length in days. Defaults to `0`.                                                                                                                                                                              |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "Success",
      "message": "Plan and pricing created successfully.",
      "data": {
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
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A created plan returns `Success`. |
    | `message` | Human-readable result. A created plan returns `Plan and pricing created successfully.` |
    | `data` | The saved plan and its pricing. Parameter descriptions are explained in the [`data` Object Parameters](https://docs.payu.in/reference/create-subscription-plan#data-object-parameters) section. |

    ### `data` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `plan` | The saved plan. Parameter descriptions are explained in the [`plan` Object Parameters](https://docs.payu.in/reference/create-subscription-plan#plan-object-parameters) section. |
    | `pricing` | The active pricing version. Parameter descriptions are explained in the [`data.pricing` Object Parameters](https://docs.payu.in/reference/create-subscription-plan#datapricing-object-parameters) section. |

    ### `plan` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `planId` | PayU identifier of the plan. |
    | `merchantPlanId` | Merchant-side identifier sent in the request. |
    | `planName` | Plan name. |
    | `description` | Plan description. |
    | `planType` | Plan type, such as `RECURRING`, `ONE_TIME`, or `HYBRID`. |
    | `status` | Plan status, such as `DRAFT`, `ACTIVE`, `INACTIVE`, or `ARCHIVED`. |
    | `currency` | Three-letter currency code. |
    | `notes` | Notes stored on the plan. |
    | `addedOn` | Time the plan was created. |
    | `updatedOn` | Time the plan was last updated. |
    | `createdBy` | Merchant ID recorded as the creator. |

    ### `data.pricing` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `priceId` | Identifier of this pricing version. |
    | `planId` | Plan this pricing belongs to. |
    | `versionNumber` | Pricing version. The first version is `1`. |
    | `billingFrequency` | Billing frequency, such as `MONTHLY`. |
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

<Accordion title="Plan name is required" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Plan name is required",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when `planName` is missing or blank.

  **Recommended Fix:** Send a `planName` between 4 and 100 characters and retry.
</Accordion>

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

<Accordion title="Plan with same name already exists for merchant" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Plan with same name already exists for merchant",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when this merchant already has an active plan with the same `planName`.

  **Recommended Fix:** Use a different `planName`, or update the existing plan.
</Accordion>