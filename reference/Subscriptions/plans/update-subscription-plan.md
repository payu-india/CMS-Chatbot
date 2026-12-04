---
title: Update a Subscription Plan
excerpt: Change the name, description, notes, status, or pricing of an active or draft subscription plan for the merchant in the MId header.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to update a subscription plan. The call fails when the body does not change any stored field.

<Cards>
  <Card title="Method">
    PATCH
  </Card>

  <Card title="Endpoint">
    /subscription_service/api/v1/plans/{planId}
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL**                                      |
| :--------------------- | :------------------------------------------- |
| Test Environment       | `https://test.payu.in/subscription_service/api/v1/plans/{planId}` |
| Production Environment | `https://info.payu.in/subscription_service/api/v1/plans/{planId}` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
        curl -X PATCH "https://test.payu.in/subscription_service/api/v1/plans/4821" \
    -H "Content-Type: application/json" \
    -H "MId: 134220" \
    -d '{
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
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
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
    }
    """;
            HttpRequest.Builder requestBuilder = HttpRequest.newBuilder()
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans/4821"))
                .method("PATCH", HttpRequest.BodyPublishers.ofString(body));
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

    url = "https://test.payu.in/subscription_service/api/v1/plans/4821"
    headers = {
        "Content-Type": "application/json",
        "MId": "134220"
    }
    payload = '''{
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
    }'''
    response = requests.request("PATCH", url, headers=headers, data=payload)
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans/4821",
        CURLOPT_CUSTOMREQUEST => "PATCH",
        CURLOPT_POSTFIELDS => '{
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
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
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans/4821", {
      method: "PATCH",
      headers: {
          "Content-Type": "application/json",
          "MId": "134220"
      },
      body: `{
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
    }`
    });
    console.log(await response.text());
    ```
    ```csharp
        using System.Net.Http;
    using System.Text;

    var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Patch, "https://test.payu.in/subscription_service/api/v1/plans/4821");
            request.Headers.Add("Content-Type", "application/json");
            request.Headers.Add("MId", "134220");
    request.Content = new StringContent("""{
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
    }""", Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
        require "net/http"
    require "uri"
    require "json"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans/4821")
    request = Net::HTTP::Patch.new(uri)
    request["Content-Type"] = "application/json"
    request["MId"] = "134220"
    request.body = %q({
      "planName": "Monthly streaming plus",
      "description": "Billed every month",
      "notes": "Price revised",
      "autopayLimit": 599.00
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
    | <RequiredStar param="MId" /> | `string` Header. Merchant ID. The service reads `MId` first and uses `mid` when `MId` is absent. |
    | `mid` | `string` Header. Alternate merchant ID used only when `MId` is absent. |
    | <RequiredStar param="planId" /> | `integer` Path. PayU identifier of the plan. |
    | `planName` | `string` Replacement plan name, from 4 to 255 characters. |
    | `description` | `string` Replacement description. |
    | `planStatus` | `string` Replacement status. Possible values: <ul><li><code>DRAFT</code></li><li><code>ACTIVE</code></li><li><code>INACTIVE</code></li><li><code>ARCHIVED</code></li></ul> |
    | `notes` | `string` Replacement notes. |
    | `setupAmount` | `float` Replacement mandate amount. Must be greater than 0. |
    | `autopayLimit` | `float` Replacement autopay limit. Must be greater than 0. |
    | `upfrontAmount` | `float` Replacement up-front amount. Zero or greater. |
    | `billingInterval` | `integer` Replacement billing interval, from 1 to 36. |
    | `freeTrial` | `integer` Replacement free-trial value sent on the update body. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "UPDATE",
      "message": "Subscription plan updated successfully.",
      "data": {
        "plan": {
          "planId": 4821,
          "merchantPlanId": "plan_monthly_199",
          "planName": "Monthly streaming plus",
          "description": "Billed every month",
          "planType": "RECURRING",
          "status": "ACTIVE",
          "currency": "INR",
          "notes": "Price revised",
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
          "autopayLimit": 599.0,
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
    | `status` | Result of the call. An updated plan returns `UPDATE`. |
    | `message` | Human-readable result. An updated plan returns `Subscription plan updated successfully.` |
    | `data` | The saved plan and active pricing. Parameter descriptions are explained in the [`data` Object Parameters](https://docs.payu.in/reference/update-subscription-plan#data-object-parameters) section. |

    ### `data` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `plan` | The saved plan. Parameter descriptions are explained in the [`plan` Object Parameters](https://docs.payu.in/reference/update-subscription-plan#plan-object-parameters) section. |
    | `pricing` | The active pricing version. Parameter descriptions are explained in the [`pricing` Object Parameters](https://docs.payu.in/reference/update-subscription-plan#pricing-object-parameters) section. |

    ### `plan` Object

    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `planId` | PayU identifier of the plan. |
    | `planName` | Plan name after the update. |
    | `description` | Plan description. |
    | `planType` | Plan type. |
    | `status` | Plan status. |
    | `currency` | Three-letter currency code. |
    | `notes` | Notes stored on the plan. |
    | `merchantPlanId` | Merchant-side identifier of the plan. |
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

<Accordion title="No changes detected" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "No changes detected",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when the body does not change any stored plan or pricing field.

  **Recommended Fix:** Send at least one field that differs from the stored plan and retry.
</Accordion>

<Accordion title="Cannot update archived plan" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Cannot update archived plan",
    "errorCode": "ERR_400",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when the plan status is `ARCHIVED`.

  **Recommended Fix:** Create a new plan, or update a plan that is `ACTIVE` or `DRAFT`.
</Accordion>

<Accordion title="Subscription plan not found" icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Subscription plan not found",
    "errorCode": "404",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when `planId` does not belong to the merchant in the header.

  **Recommended Fix:** Send a `planId` that belongs to this merchant and retry.
</Accordion>
