---
title: Receive a Refund Result
excerpt: Use this endpoint to receive a refund notification.
updatedAt: 2026-12-02T03:45:00.000Z
hidden: true
---

# Receive a Refund Result

No field is required. The body may be the standard refund callback or the migrated shape with paymentId, refundId, refundAmount, and refundStatus.

Use this endpoint to receive a refund notification.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/refundCallback
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback` |
| Production Environment | `https://api.payu.in/partner/refundCallback` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback' \
    --header 'Content-Type: application/json' \
    --data-raw '{
      "mihpayid": "403993715521855092",
      "request_id": "REQ1001",
      "amt": "100.00",
      "status": "success",
      "token": "refund_token_001",
      "bank_ref_num": "1234567890",
      "bank_arn": "ARN1001",
      "refund_mode": "CC",
      "action": "refund",
      "merchantTxnId": "TXN1001",
      "partnerName": "Partner",
      "remark": "Refund completed",
      "key": "smsPlusDemo",
      "additionalValue1": "value1",
      "additionalValue2": "value2",
      "paymentId": "403993715521855092",
      "refundId": "REF1001",
      "refundAmount": "100.00",
      "refundStatus": "Refund Completed",
      "notificationId": "NOTIF1001",
      "completedOn": "2026-11-25T10:00:00",
      "addedOn": "2026-11-25T09:00:00"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"mihpayid\": \"403993715521855092\", \"request_id\": \"REQ1001\", \"amt\": \"100.00\", \"status\": \"success\", \"token\": \"refund_token_001\", \"bank_ref_num\": \"1234567890\", \"bank_arn\": \"ARN1001\", \"refund_mode\": \"CC\", \"action\": \"refund\", \"merchantTxnId\": \"TXN1001\", \"partnerName\": \"Partner\", \"remark\": \"Refund completed\", \"key\": \"smsPlusDemo\", \"additionalValue1\": \"value1\", \"additionalValue2\": \"value2\", \"paymentId\": \"403993715521855092\", \"refundId\": \"REF1001\", \"refundAmount\": \"100.00\", \"refundStatus\": \"Refund Completed\", \"notificationId\": \"NOTIF1001\", \"completedOn\": \"2026-11-25T10:00:00\", \"addedOn\": \"2026-11-25T09:00:00\"}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback"))
            .header("Content-Type", "application/json")
            .method("POST", HttpRequest.BodyPublishers.ofString(body))
            .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
      }
    }
    ```
    ```python
    import requests

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback"
    headers = {
        "Content-Type": "application/json"
    }
    payload = {
        "mihpayid": "403993715521855092",
        "request_id": "REQ1001",
        "amt": "100.00",
        "status": "success",
        "token": "refund_token_001",
        "bank_ref_num": "1234567890",
        "bank_arn": "ARN1001",
        "refund_mode": "CC",
        "action": "refund",
        "merchantTxnId": "TXN1001",
        "partnerName": "Partner",
        "remark": "Refund completed",
        "key": "smsPlusDemo",
        "additionalValue1": "value1",
        "additionalValue2": "value2",
        "paymentId": "403993715521855092",
        "refundId": "REF1001",
        "refundAmount": "100.00",
        "refundStatus": "Refund Completed",
        "notificationId": "NOTIF1001",
        "completedOn": "2026-11-25T10:00:00",
        "addedOn": "2026-11-25T09:00:00"
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"mihpayid\": \"403993715521855092\", \"request_id\": \"REQ1001\", \"amt\": \"100.00\", \"status\": \"success\", \"token\": \"refund_token_001\", \"bank_ref_num\": \"1234567890\", \"bank_arn\": \"ARN1001\", \"refund_mode\": \"CC\", \"action\": \"refund\", \"merchantTxnId\": \"TXN1001\", \"partnerName\": \"Partner\", \"remark\": \"Refund completed\", \"key\": \"smsPlusDemo\", \"additionalValue1\": \"value1\", \"additionalValue2\": \"value2\", \"paymentId\": \"403993715521855092\", \"refundId\": \"REF1001\", \"refundAmount\": \"100.00\", \"refundStatus\": \"Refund Completed\", \"notificationId\": \"NOTIF1001\", \"completedOn\": \"2026-11-25T10:00:00\", \"addedOn\": \"2026-11-25T09:00:00\"}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback", {
      method: "POST",
      headers: {
      "Content-Type": "application/json"
    },
      body: JSON.stringify({
      "mihpayid": "403993715521855092",
      "request_id": "REQ1001",
      "amt": "100.00",
      "status": "success",
      "token": "refund_token_001",
      "bank_ref_num": "1234567890",
      "bank_arn": "ARN1001",
      "refund_mode": "CC",
      "action": "refund",
      "merchantTxnId": "TXN1001",
      "partnerName": "Partner",
      "remark": "Refund completed",
      "key": "smsPlusDemo",
      "additionalValue1": "value1",
      "additionalValue2": "value2",
      "paymentId": "403993715521855092",
      "refundId": "REF1001",
      "refundAmount": "100.00",
      "refundStatus": "Refund Completed",
      "notificationId": "NOTIF1001",
      "completedOn": "2026-11-25T10:00:00",
      "addedOn": "2026-11-25T09:00:00"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback");

    request.Content = new StringContent("{\"mihpayid\": \"403993715521855092\", \"request_id\": \"REQ1001\", \"amt\": \"100.00\", \"status\": \"success\", \"token\": \"refund_token_001\", \"bank_ref_num\": \"1234567890\", \"bank_arn\": \"ARN1001\", \"refund_mode\": \"CC\", \"action\": \"refund\", \"merchantTxnId\": \"TXN1001\", \"partnerName\": \"Partner\", \"remark\": \"Refund completed\", \"key\": \"smsPlusDemo\", \"additionalValue1\": \"value1\", \"additionalValue2\": \"value2\", \"paymentId\": \"403993715521855092\", \"refundId\": \"REF1001\", \"refundAmount\": \"100.00\", \"refundStatus\": \"Refund Completed\", \"notificationId\": \"NOTIF1001\", \"completedOn\": \"2026-11-25T10:00:00\", \"addedOn\": \"2026-11-25T09:00:00\"}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/refundCallback")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request.body = {"mihpayid": "403993715521855092", "request_id": "REQ1001", "amt": "100.00", "status": "success", "token": "refund_token_001", "bank_ref_num": "1234567890", "bank_arn": "ARN1001", "refund_mode": "CC", "action": "refund", "merchantTxnId": "TXN1001", "partnerName": "Partner", "remark": "Refund completed", "key": "smsPlusDemo", "additionalValue1": "value1", "additionalValue2": "value2", "paymentId": "403993715521855092", "refundId": "REF1001", "refundAmount": "100.00", "refundStatus": "Refund Completed", "notificationId": "NOTIF1001", "completedOn": "2026-11-25T10:00:00", "addedOn": "2026-11-25T09:00:00"}.to_json
    response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: uri.scheme == "https") { |http| http.request(request) }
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
| <RequiredStar param="Content-Type" /> | `string` Send the body as `application/json`. |
| `mihpayid` | `string` Mihpayid. |
| `request_id` | `string` Request id. |
| `amt` | `string` Refunded amount on the non-migrated payload. |
| `status` | `string` Non-migrated status. PartnerService treats success, queued, and failure. |
| `token` | `string` Token. |
| `bank_ref_num` | `string` Bank ref num. |
| `bank_arn` | `string` Bank arn. |
| `refund_mode` | `string` Refund mode. |
| `action` | `string` Action. |
| `merchantTxnId` | `string` MerchantTxnId. |
| `partnerName` | `string` PartnerName. |
| `remark` | `string` Remark. |
| `key` | `string` Key. |
| `additionalValue1` | `string` AdditionalValue1. |
| `additionalValue2` | `string` AdditionalValue2. |
| `paymentId` | `string` Migrated payload. Same role as mihpayid. |
| `refundId` | `string` Migrated payload. Same role as request_id. |
| `refundAmount` | `string` RefundAmount. |
| `refundStatus` | `string` Migrated payload. Code comment says the value is Refund Completed. |
| `notificationId` | `string` NotificationId. |
| `completedOn` | `string` CompletedOn. |
| `addedOn` | `string` AddedOn. |
  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```text Response
    processRefundCallbackResponse returns void. PayU does not document a JSON acknowledgement body.
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
| `200` | processRefundCallbackResponse returns void. PayU does not document a JSON acknowledgement body. |
  </Tab>
</Tabs>
