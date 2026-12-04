---
title: Delete a Subscription Plan
excerpt: Archive an active or draft subscription plan for the merchant in the MId header. The stored status becomes ARCHIVED.
updatedAt: 2026-12-02T14:15:00.000Z
hidden: true
---
Use this endpoint to delete a subscription plan. The service archives the plan instead of removing the row.

<Cards>
  <Card title="Method">
    DELETE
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
        curl -X DELETE "https://test.payu.in/subscription_service/api/v1/plans/4821" \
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
                .uri(URI.create("https://test.payu.in/subscription_service/api/v1/plans/4821"))
                .DELETE()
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

    response = requests.delete("https://test.payu.in/subscription_service/api/v1/plans/4821", headers={
        "MId": "134220",
        "Accept": "application/json"
    })
    print(response.text)
    ```
    ```php
        <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
        CURLOPT_URL => "https://test.payu.in/subscription_service/api/v1/plans/4821",
        CURLOPT_CUSTOMREQUEST => "DELETE",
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
        const response = await fetch("https://test.payu.in/subscription_service/api/v1/plans/4821", {
      method: "DELETE",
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
    var response = await client.DeleteAsync("https://test.payu.in/subscription_service/api/v1/plans/4821");
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
        require "net/http"
    require "uri"

    uri = URI("https://test.payu.in/subscription_service/api/v1/plans/4821")
    request = Net::HTTP::Delete.new(uri)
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
    | <RequiredStar param="planId" /> | `integer` Path. PayU identifier of an `ACTIVE` or `DRAFT` plan. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "status": "DELETE",
      "message": "Subscription plan deleted successfully."
    }
    ```

  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
    | `status` | Result of the call. A deleted plan returns `DELETE`. |
    | `message` | Human-readable result. A deleted plan returns `Subscription plan deleted successfully.` |
  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="Plan not found." icon="fa-bug">
  ```json Error Response
  {
    "status": 0,
    "message": "Plan not found.",
    "errorCode": "404",
    "traceId": "7f3c1a9e4b2d4c88"
  }
  ```


  **Reason:** This error occurs when `planId` is missing, or the plan is not `ACTIVE` or `DRAFT` for this merchant.

  **Recommended Fix:** Send the `planId` of an `ACTIVE` or `DRAFT` plan that belongs to this merchant.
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
