---
updatedAt: 2026-12-01T09:45:00.000Z
hidden: true
---

# Generate a Bolt Hash

Generate the hash used to launch Bolt. Required headers are Authorization, X-PayU-Reseller-UUID, and X-PayU-Merchant-ID. The 200 body is the launch payload, not a status wrapper. Only non-null fields are serialized. The hash preimage is `key|txnid|amount|productinfo|firstname|email|udf1|udf2|udf3|udf4|udf5||||||SALT`, with `|additional_charges` and `|paisa_mecode` appended only when those values are present.

Use this endpoint to generate the hash used to launch Bolt.

<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /partner/bolt/generateHash
  </Card>
</Cards>

***

## Environment

| **Environment**        | **URL** |
| :--------------------- | :------ |
| Test Environment       | `https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash` |
| Production Environment | `https://api.payu.in/partner/bolt/generateHash` |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    ```curl
    curl --location --request POST 'https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123' \
    --header 'X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c' \
    --header 'X-PayU-Merchant-ID: 8739528' \
    --data-raw '{
      "txnid": "TXN1001",
      "amount": "1000.00",
      "productinfo": "Order",
      "firstname": "John",
      "lastname": "Doe",
      "email": "customer@example.com",
      "phone": "9999999999",
      "surl": "https://merchant.example.com/success",
      "furl": "https://merchant.example.com/failure",
      "udf1": "custom_value_1",
      "udf2": "custom_value_2",
      "udf3": "custom_value_3",
      "udf4": "custom_value_4",
      "udf5": "web",
      "additional_charges": "0.00",
      "paisa_mecode": "paisa_mecode",
      "pg": "CC",
      "bankcode": "HDFC",
      "drop_category": "NB",
      "enforce_paymethod": "UPI",
      "custom_note": "Deliver before 6 PM",
      "note_category": "delivery"
    }'
    ```
    ```java
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class PartnerRequest {
      public static void main(String[] args) throws Exception {
        String body = "{\"txnid\": \"TXN1001\", \"amount\": \"1000.00\", \"productinfo\": \"Order\", \"firstname\": \"John\", \"lastname\": \"Doe\", \"email\": \"customer@example.com\", \"phone\": \"9999999999\", \"surl\": \"https://merchant.example.com/success\", \"furl\": \"https://merchant.example.com/failure\", \"udf1\": \"custom_value_1\", \"udf2\": \"custom_value_2\", \"udf3\": \"custom_value_3\", \"udf4\": \"custom_value_4\", \"udf5\": \"web\", \"additional_charges\": \"0.00\", \"paisa_mecode\": \"paisa_mecode\", \"pg\": \"CC\", \"bankcode\": \"HDFC\", \"drop_category\": \"NB\", \"enforce_paymethod\": \"UPI\", \"custom_note\": \"Deliver before 6 PM\", \"note_category\": \"delivery\"}";
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash"))
            .header("Content-Type", "application/json")
            .header("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123")
            .header("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c")
            .header("X-PayU-Merchant-ID", "8739528")
            .method("POST", HttpRequest.BodyPublishers.ofString(body))
            .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
      }
    }
    ```
    ```python
    import requests

    url = "https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash"
    headers = {
        "Content-Type": "application/json",
        "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
        "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
        "X-PayU-Merchant-ID": "8739528"
    }
    payload = {
        "txnid": "TXN1001",
        "amount": "1000.00",
        "productinfo": "Order",
        "firstname": "John",
        "lastname": "Doe",
        "email": "customer@example.com",
        "phone": "9999999999",
        "surl": "https://merchant.example.com/success",
        "furl": "https://merchant.example.com/failure",
        "udf1": "custom_value_1",
        "udf2": "custom_value_2",
        "udf3": "custom_value_3",
        "udf4": "custom_value_4",
        "udf5": "web",
        "additional_charges": "0.00",
        "paisa_mecode": "paisa_mecode",
        "pg": "CC",
        "bankcode": "HDFC",
        "drop_category": "NB",
        "enforce_paymethod": "UPI",
        "custom_note": "Deliver before 6 PM",
        "note_category": "delivery"
    }

    response = requests.request("POST", url, headers=headers, json=payload)
    print(response.text)
    ```
    ```php
    <?php
    $curl = curl_init();
    curl_setopt_array($curl, [
      CURLOPT_URL => "https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash",
      CURLOPT_CUSTOMREQUEST => "POST",
      CURLOPT_POSTFIELDS => "{\"txnid\": \"TXN1001\", \"amount\": \"1000.00\", \"productinfo\": \"Order\", \"firstname\": \"John\", \"lastname\": \"Doe\", \"email\": \"customer@example.com\", \"phone\": \"9999999999\", \"surl\": \"https://merchant.example.com/success\", \"furl\": \"https://merchant.example.com/failure\", \"udf1\": \"custom_value_1\", \"udf2\": \"custom_value_2\", \"udf3\": \"custom_value_3\", \"udf4\": \"custom_value_4\", \"udf5\": \"web\", \"additional_charges\": \"0.00\", \"paisa_mecode\": \"paisa_mecode\", \"pg\": \"CC\", \"bankcode\": \"HDFC\", \"drop_category\": \"NB\", \"enforce_paymethod\": \"UPI\", \"custom_note\": \"Deliver before 6 PM\", \"note_category\": \"delivery\"}",
      CURLOPT_HTTPHEADER => ["Content-Type: application/json", "Authorization: Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123", "X-PayU-Reseller-UUID: 11ed-933c-ece48d50-a41d-023f883eb17c", "X-PayU-Merchant-ID: 8739528"],
      CURLOPT_RETURNTRANSFER => true,
    ]);
    echo curl_exec($curl);
    curl_close($curl);
    ```
    ```javascript
    const response = await fetch("https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash", {
      method: "POST",
      headers: {
      "Content-Type": "application/json",
      "Authorization": "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123",
      "X-PayU-Reseller-UUID": "11ed-933c-ece48d50-a41d-023f883eb17c",
      "X-PayU-Merchant-ID": "8739528"
    },
      body: JSON.stringify({
      "txnid": "TXN1001",
      "amount": "1000.00",
      "productinfo": "Order",
      "firstname": "John",
      "lastname": "Doe",
      "email": "customer@example.com",
      "phone": "9999999999",
      "surl": "https://merchant.example.com/success",
      "furl": "https://merchant.example.com/failure",
      "udf1": "custom_value_1",
      "udf2": "custom_value_2",
      "udf3": "custom_value_3",
      "udf4": "custom_value_4",
      "udf5": "web",
      "additional_charges": "0.00",
      "paisa_mecode": "paisa_mecode",
      "pg": "CC",
      "bankcode": "HDFC",
      "drop_category": "NB",
      "enforce_paymethod": "UPI",
      "custom_note": "Deliver before 6 PM",
      "note_category": "delivery"
    })
    });
    console.log(await response.text());
    ```
    ```csharp
    using var client = new HttpClient();
    var request = new HttpRequestMessage(HttpMethod.Post, "https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash");
    request.Headers.TryAddWithoutValidation("Authorization", "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123");
    request.Headers.TryAddWithoutValidation("X-PayU-Reseller-UUID", "11ed-933c-ece48d50-a41d-023f883eb17c");
    request.Headers.TryAddWithoutValidation("X-PayU-Merchant-ID", "8739528");
    request.Content = new StringContent("{\"txnid\": \"TXN1001\", \"amount\": \"1000.00\", \"productinfo\": \"Order\", \"firstname\": \"John\", \"lastname\": \"Doe\", \"email\": \"customer@example.com\", \"phone\": \"9999999999\", \"surl\": \"https://merchant.example.com/success\", \"furl\": \"https://merchant.example.com/failure\", \"udf1\": \"custom_value_1\", \"udf2\": \"custom_value_2\", \"udf3\": \"custom_value_3\", \"udf4\": \"custom_value_4\", \"udf5\": \"web\", \"additional_charges\": \"0.00\", \"paisa_mecode\": \"paisa_mecode\", \"pg\": \"CC\", \"bankcode\": \"HDFC\", \"drop_category\": \"NB\", \"enforce_paymethod\": \"UPI\", \"custom_note\": \"Deliver before 6 PM\", \"note_category\": \"delivery\"}", System.Text.Encoding.UTF8, "application/json");
    var response = await client.SendAsync(request);
    Console.WriteLine(await response.Content.ReadAsStringAsync());
    ```
    ```ruby
    require "net/http"
    require "json"
    uri = URI("https://test-partnerapilayer.payu.in/apilayer/partner/bolt/generateHash")
    request = Net::HTTP::Post.new(uri)
    request["Content-Type"] = "application/json"
    request["Authorization"] = "Bearer d4e5f6a7b8c90123456789abcdef0123456789abcdef0123456789abcdef0123"
    request["X-PayU-Reseller-UUID"] = "11ed-933c-ece48d50-a41d-023f883eb17c"
    request["X-PayU-Merchant-ID"] = "8739528"
    request.body = {"txnid": "TXN1001", "amount": "1000.00", "productinfo": "Order", "firstname": "John", "lastname": "Doe", "email": "customer@example.com", "phone": "9999999999", "surl": "https://merchant.example.com/success", "furl": "https://merchant.example.com/failure", "udf1": "custom_value_1", "udf2": "custom_value_2", "udf3": "custom_value_3", "udf4": "custom_value_4", "udf5": "web", "additional_charges": "0.00", "paisa_mecode": "paisa_mecode", "pg": "CC", "bankcode": "HDFC", "drop_category": "NB", "enforce_paymethod": "UPI", "custom_note": "Deliver before 6 PM", "note_category": "delivery"}.to_json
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
| <RequiredStar param="Authorization" /> | `string` Bearer access token. |
| <RequiredStar param="X-PayU-Reseller-UUID" /> | `string` X-PayU-Reseller-UUID. |
| <RequiredStar param="X-PayU-Merchant-ID" /> | `string` X-PayU-Merchant-ID. |
| <RequiredStar param="txnid" /> | `string` Txnid. |
| <RequiredStar param="amount" /> | `string` Amount. |
| <RequiredStar param="productinfo" /> | `string` Productinfo. |
| <RequiredStar param="firstname" /> | `string` Letters and spaces, 1 to 128 characters. |
| `lastname` | `string` Letters and spaces, up to 128 characters. |
| <RequiredStar param="email" /> | `string` Email. |
| <RequiredStar param="phone" /> | `string` 5 to 16 digits. |
| <RequiredStar param="surl" /> | `string` Surl. |
| <RequiredStar param="furl" /> | `string` Furl. |
| `udf1` | `string` Udf1. |
| `udf2` | `string` Udf2. |
| `udf3` | `string` Udf3. |
| `udf4` | `string` Udf4. |
| `udf5` | `string` Udf5. |
| `additional_charges` | `string` Additional charges. |
| `paisa_mecode` | `string` Paisa mecode. |
| `pg` | `string` Pg. |
| `bankcode` | `string` Bankcode. |
| `drop_category` | `string` Drop category. |
| `enforce_paymethod` | `string` Enforce paymethod. |
| `custom_note` | `string` Custom note. |
| `note_category` | `string` Note category. |


  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    ```json Success Response
    {
      "key": "smsPlusDemo",
      "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "txnid": "TXN1001",
      "amount": "10.00",
      "productinfo": "Order",
      "firstname": "John",
      "email": "customer@example.com",
      "phone": "9999999999",
      "surl": "https://merchant.example.com/success",
      "furl": "https://merchant.example.com/failure"
    }
    ```
    ```json Error Response
    {
      "errors": [
        "txnid is mandatory param."
      ]
    }
    ```
    ```json Error Response
    {
      "error": "Invalid Auth token"
    }
    ```
  </Tab>

  <Tab title="Parameters and Description">
    | **Parameter** | **Description** |
    | :------------ | :-------------- |
| `key` | Key. |
| `hash` | Launch hash. The preimage is `key|txnid|amount|productinfo|firstname|email|udf1|udf2|udf3|udf4|udf5||||||SALT`, with `|additional_charges` and `|paisa_mecode` appended only when those values are present. |
| `txnid` | Txnid. |
| `amount` | Amount. |
| `productinfo` | Productinfo. |
| `firstname` | Firstname. |
| `email` | Email. |
| `phone` | Phone. |
| `surl` | Surl. |
| `furl` | Furl. |


  </Tab>
</Tabs>

***

## Errors

Below are the failure scenarios.

<Accordion title="txnid is mandatory param" icon="fa-bug">
  ```json Error Response
    {
      "errors": [
        "txnid is mandatory param."
      ]
    }
    ```

  **Reason:** txnid is mandatory param.

  **Recommended Fix:** txnid is mandatory param.
</Accordion>
<Accordion title="Invalid Auth token" icon="fa-bug">
  ```json Error Response
    {
      "error": "Invalid Auth token"
    }
    ```

  **Reason:** Invalid Auth token.

  **Recommended Fix:** Invalid Auth token.
</Accordion>
