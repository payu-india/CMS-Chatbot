---
updatedAt: {{YYYY-MM-DDTHH:MM:SS.000Z}}
---

# {{PAGE_TITLE}}

<!-- SUBTITLE: 1–2 sentences, SEO-optimized. Mention payment methods, feature name, and what the developer achieves. -->
{{SUBTITLE}}

<!-- OVERVIEW: One sentence starting with "Use this endpoint to…" -->
{{OVERVIEW_SENTENCE}}

<!-- OPTIONAL PAYMENT METHOD / USE CASE LIST: Include only when the endpoint supports multiple methods or scenarios. Delete these lines if not needed. -->
* {{PAYMENT_METHOD_OR_USE_CASE_1}}
* {{PAYMENT_METHOD_OR_USE_CASE_2}}
* {{PAYMENT_METHOD_OR_USE_CASE_3}}

<Cards>
  <Card title="Method">
    {{HTTP_METHOD}}
  </Card>

  <Card title="Endpoint">
    {{ENDPOINT_PATH}}
  </Card>
</Cards>

***

## Environment

|                        |                            |
| :--------------------- | :------------------------- |
| Test Environment       | `{{TEST_ENV_URL}}`         |
| Production Environment | `{{PROD_ENV_URL}}`         |

***

## Sample Request

<Tabs>
  <Tab title="Request Payload">
    <!-- SINGLE PAYMENT METHOD: Use this block when there is only one request structure.
         Remove the MULTIPLE PAYMENT METHODS block below. -->
    ```curl
    {{CURL_SAMPLE}}
    ```
    ```java
    {{JAVA_SAMPLE}}
    ```
    ```python
    {{PYTHON_SAMPLE}}
    ```
    ```php
    {{PHP_SAMPLE}}
    ```
    ```javascript
    {{JAVASCRIPT_SAMPLE}}
    ```
    ```csharp
    {{CSHARP_SAMPLE}}
    ```
    ```ruby
    {{RUBY_SAMPLE}}
    ```

    <!-- MULTIPLE PAYMENT METHODS: Use this block when different payment methods have different request bodies.
         Provide all 7 languages for each method. Remove the SINGLE PAYMENT METHOD block above.
         Code block title format: LanguageId PaymentMethodName -->
    ```curl {{VARIANT_1_NAME}}
    {{VARIANT_1_CURL_SAMPLE}}
    ```
    ```java {{VARIANT_1_NAME}}
    {{VARIANT_1_JAVA_SAMPLE}}
    ```
    ```python {{VARIANT_1_NAME}}
    {{VARIANT_1_PYTHON_SAMPLE}}
    ```
    ```php {{VARIANT_1_NAME}}
    {{VARIANT_1_PHP_SAMPLE}}
    ```
    ```javascript {{VARIANT_1_NAME}}
    {{VARIANT_1_JS_SAMPLE}}
    ```
    ```csharp {{VARIANT_1_NAME}}
    {{VARIANT_1_CSHARP_SAMPLE}}
    ```
    ```ruby {{VARIANT_1_NAME}}
    {{VARIANT_1_RUBY_SAMPLE}}
    ```
    ```curl {{VARIANT_2_NAME}}
    {{VARIANT_2_CURL_SAMPLE}}
    ```
    ```java {{VARIANT_2_NAME}}
    {{VARIANT_2_JAVA_SAMPLE}}
    ```
    ```python {{VARIANT_2_NAME}}
    {{VARIANT_2_PYTHON_SAMPLE}}
    ```
    ```php {{VARIANT_2_NAME}}
    {{VARIANT_2_PHP_SAMPLE}}
    ```
    ```javascript {{VARIANT_2_NAME}}
    {{VARIANT_2_JS_SAMPLE}}
    ```
    ```csharp {{VARIANT_2_NAME}}
    {{VARIANT_2_CSHARP_SAMPLE}}
    ```
    ```ruby {{VARIANT_2_NAME}}
    {{VARIANT_2_RUBY_SAMPLE}}
    ```
  </Tab>

  <Tab title="Parameter and Description">
    <Callout icon="fad fa-table" theme="success">
      ### **Mandatory Parameters**

      Parameters marked with <RequiredStar /> is mandatory.
    </Callout>

    <!-- ================================================================
    MAIN PARAMETERS TABLE

    - Mandatory params  → <RequiredStar param="name" />
    - Optional params   → `name`  (backtick inline code)
    - Data type         → backtick code at the start of description column
    - Enum values       → <ul><li> HTML inside the description cell
    - Object params     → `JSON` type + anchor link to ### sub-section below
    - Array of objects  → `array of objects` type + anchor link to ### sub-section
    - Array primitives  → `array of string` / `array of integer` — no sub-section
    ================================================================ -->

    | **Parameter**                                    | **Description**                                                                                                                                                                                                              |
    | :----------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="key" />                     | `varchar` The unique Merchant Key provided by PayU for your account.                                                                                                                                                         |
    | <RequiredStar param="command" />                 | `varchar` The API command. Possible values: <ul><li>**For {{VARIANT_1}}:** <code>{{COMMAND_1}}</code></li><li>**For {{VARIANT_2}}:** <code>{{COMMAND_2}}</code></li></ul>                                                     |
    | `{{OPTIONAL_PARAM}}`                             | `{{DATA_TYPE}}` {{OPTIONAL_PARAM_DESCRIPTION}}                                                                                                                                                                               |
    | `{{OBJECT_PARAM}}`                               | `JSON` {{OBJECT_PARAM_OVERVIEW}}. Parameter descriptions are explained in the [`{{OBJECT_PARAM}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{object-param}}-object-parameters) section.                                                           |
    | `{{ARRAY_PRIMITIVE_PARAM}}`                      | `array of string` {{ARRAY_PRIMITIVE_DESCRIPTION}}                                                                                                                                                                            |
    | `{{ARRAY_OBJECT_PARAM}}`                         | `array of objects` {{ARRAY_OBJECT_OVERVIEW}}. Parameter descriptions are explained in the [`{{ARRAY_OBJECT_PARAM}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{array-object-param}}-object-parameters) section.                                   |
    | <RequiredStar param="hash" />                    | `varchar` SHA-512 hash string generated by encrypting request parameters to prevent tampering. Calculated using: `hash = sha512(key\|command\|var1\|SALT)`                                                                   |

    <!-- ================================================================
    OBJECT PARAMETER SUB-SECTION  (1 level deep)

    One ### section per object-type parameter in the main table.
    Object name in backticks in the heading.
    Same mandatory/optional and data-type formatting rules as main table.
    ================================================================ -->

    ### `{{OBJECT_PARAM}}` Object

    | **Parameter**                                     | **Description**                                                                                                                                                                                                              |
    | :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="{{NESTED_REQUIRED_1}}" />    | `string` {{NESTED_REQUIRED_1_DESCRIPTION}}                                                                                                                                                                                   |
    | <RequiredStar param="{{NESTED_REQUIRED_2}}" />    | `string` {{NESTED_REQUIRED_2_DESCRIPTION}}                                                                                                                                                                                   |
    | `{{NESTED_OPTIONAL_1}}`                           | `{{DATA_TYPE}}` {{NESTED_OPTIONAL_1_DESCRIPTION}}                                                                                                                                                                            |
    | `{{NESTED_OPTIONAL_2}}`                           | `{{DATA_TYPE}}` {{NESTED_OPTIONAL_2_DESCRIPTION}}                                                                                                                                                                            |

    <!-- ================================================================
    NESTED OBJECT WITHIN AN OBJECT  (2nd level deep)

    Use when a parameter inside the object above is itself an object.
    Add the reference row to the parent table above, then add this sub-section.
    Heading uses dot notation: `parentObject.childObject` Object
    ================================================================ -->

    <!-- Add this row to the parent object table above first:
    | `{{CHILD_OBJECT_PARAM}}` | `JSON` {{CHILD_OBJECT_OVERVIEW}}. Parameter descriptions are explained in the [`{{CHILD_OBJECT_PARAM}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{child-object-param}}-object-parameters) section. | -->

    ### `{{CHILD_OBJECT_PARAM}}` Object

    | **Parameter**                                     | **Description**                                                                                                                                                                                                              |
    | :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="{{DEEP_REQUIRED_1}}" />      | `string` {{DEEP_REQUIRED_1_DESCRIPTION}}                                                                                                                                                                                     |
    | `{{DEEP_OPTIONAL_1}}`                             | `{{DATA_TYPE}}` {{DEEP_OPTIONAL_1_DESCRIPTION}}                                                                                                                                                                              |

    <!-- ================================================================
    ARRAY OF OBJECTS SUB-SECTION

    Shows the structure of a single item in the array.
    If an item itself contains a nested object, add another ### sub-section.
    ================================================================ -->

    ### `{{ARRAY_OBJECT_PARAM}}` Object

    | **Parameter**                                     | **Description**                                                                                                                                                                                                              |
    | :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | <RequiredStar param="{{ARRAY_ITEM_FIELD_1}}" />   | `string` {{ARRAY_ITEM_FIELD_1_DESCRIPTION}}                                                                                                                                                                                  |
    | `{{ARRAY_ITEM_FIELD_2}}`                          | `{{DATA_TYPE}}` {{ARRAY_ITEM_FIELD_2_DESCRIPTION}}                                                                                                                                                                           |

  </Tab>
</Tabs>

***

## Sample Response

<Tabs>
  <Tab title="Response Payload">
    <!-- SINGLE RESPONSE: Use when there is only one response format. Remove the multi-variant blocks below. -->
    ```json Success Response
    {{SUCCESS_RESPONSE_JSON}}
    ```
    ```json Error Response
    {{ERROR_RESPONSE_JSON}}
    ```

    <!-- MULTIPLE VARIANTS: Use when different payment methods or scenarios return different shapes.
         Success block followed immediately by Error block for each method.
         Omit the Error block for a method if no error sample is provided in the requirements.
         Remove the single-response block above and add as many method pairs as needed. -->
    ```json {{VARIANT_1_NAME}} - Success Response
    {{VARIANT_1_SUCCESS_JSON}}
    ```
    ```json {{VARIANT_1_NAME}} - Error Response
    {{VARIANT_1_ERROR_JSON}}
    ```
    ```json {{VARIANT_2_NAME}} - Success Response
    {{VARIANT_2_SUCCESS_JSON}}
    ```
    ```json {{VARIANT_2_NAME}} - Error Response
    {{VARIANT_2_ERROR_JSON}}
    ```
    ```json {{VARIANT_3_NAME}} - Success Response
    {{VARIANT_3_SUCCESS_JSON}}
    ```
    ```json {{VARIANT_3_NAME}} - Error Response
    {{VARIANT_3_ERROR_JSON}}
    ```
  </Tab>

  <Tab title="Parameters and Description">
    <!-- ================================================================
    RESPONSE PARAMETERS TABLE

    - No <Callout>. No <RequiredStar>.
    - All params use `paramName` (backtick inline code) in column 1.
    - For method-specific possible values, use <ul><li> HTML.
    - For nested objects, link to ### sub-section below.
    - For arrays of objects, link to ### sub-section below.
    ================================================================ -->

    | **Parameter**            | **Description**                                                                                                                                                                                                              |
    | :----------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | `{{RESP_PARAM_1}}`       | {{RESP_PARAM_1_DESCRIPTION}}                                                                                                                                                                                                 |
    | `{{RESP_PARAM_2}}`       | {{RESP_PARAM_2_DESCRIPTION}}                                                                                                                                                                                                 |
    | `{{STATUS_PARAM}}`       | The {{STATUS_FIELD_DESCRIPTION}}. Possible values: <ul><li>**For {{VARIANT_1}}**: <code>{{STATUS_VAL_1}}</code>, <code>{{STATUS_VAL_2}}</code></li><li>**For {{VARIANT_2}}**: <code>{{STATUS_VAL_3}}</code>, <code>{{STATUS_VAL_4}}</code></li></ul> |
    | `{{RESP_OBJECT_PARAM}}`  | The {{RESP_OBJECT_DESCRIPTION}}. Parameter descriptions are explained in the [`{{RESP_OBJECT_PARAM}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{resp-object-param}}-object-parameters) section.                                                  |
    | `{{RESP_ARRAY_PARAM}}`   | `array of objects` {{RESP_ARRAY_DESCRIPTION}}. Parameter descriptions are explained in the [`{{RESP_ARRAY_PARAM}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{resp-array-param}}-object-parameters) section.                                     |

    <!-- ================================================================
    RESPONSE NESTED OBJECT SUB-SECTION  (1 level deep)

    Same ### pattern as request objects. No RequiredStar.
    ================================================================ -->

    ### `{{RESP_OBJECT_PARAM}}` Object

    | **Parameter**              | **Description**                              |
    | :------------------------- | :------------------------------------------- |
    | `{{RESP_NESTED_PARAM_1}}`  | {{RESP_NESTED_PARAM_1_DESCRIPTION}}          |
    | `{{RESP_NESTED_PARAM_2}}`  | {{RESP_NESTED_PARAM_2_DESCRIPTION}}          |

    <!-- OBJECT WITHIN A RESPONSE OBJECT  (2nd level deep)
         Add this row to the parent table above first:
    | `{{RESP_CHILD_OBJ}}` | The {{RESP_CHILD_OBJ_DESCRIPTION}}. Parameter descriptions are explained in the [`{{RESP_CHILD_OBJ}}` Object Parameters](https://docs.payu.in/reference/{{page-slug}}#{{resp-child-obj}}-object-parameters) section. | -->

    ### `{{RESP_CHILD_OBJ}}` Object

    | **Parameter**              | **Description**                              |
    | :------------------------- | :------------------------------------------- |
    | `{{DEEP_RESP_PARAM_1}}`    | {{DEEP_RESP_PARAM_1_DESCRIPTION}}            |
    | `{{DEEP_RESP_PARAM_2}}`    | {{DEEP_RESP_PARAM_2_DESCRIPTION}}            |

    <!-- ================================================================
    RESPONSE ARRAY OF OBJECTS SUB-SECTION

    Shows the structure of a single item in the array.
    ================================================================ -->

    ### `{{RESP_ARRAY_PARAM}}` Object

    | **Parameter**              | **Description**                              |
    | :------------------------- | :------------------------------------------- |
    | `{{ARRAY_RESP_FIELD_1}}`   | {{ARRAY_RESP_FIELD_1_DESCRIPTION}}           |
    | `{{ARRAY_RESP_FIELD_2}}`   | {{ARRAY_RESP_FIELD_2_DESCRIPTION}}           |

  </Tab>
</Tabs>

***

## Errors

<!-- ================================================================
SINGLE CATEGORY: Errors not divided by payment method or error type.
Use this block by default. Replace with MULTIPLE CATEGORIES block if needed.
================================================================ -->
Below are the failure scenarios.

<Accordion title="{{ERROR_TITLE_1}}" icon="fa-bug">
  ```json Error Response
  {{ERROR_JSON_1}}
  ```

  **Reason:** {{ERROR_REASON_1}}

  **Recommended Fix:** {{ERROR_FIX_1}}
</Accordion>

<Accordion title="{{ERROR_TITLE_2}}" icon="fa-bug">
  ```json Error Response
  {{ERROR_JSON_2}}
  ```

  **Reason:** {{ERROR_REASON_2}}

  **Recommended Fix:** {{ERROR_FIX_2}}
</Accordion>

<!-- ================================================================
MULTIPLE CATEGORIES BY PAYMENT METHOD
Replace the SINGLE CATEGORY block above with the following when errors
are divided by payment method. Repeat ### sections as needed.
================================================================ -->

<!-- Below are the failure scenarios divided as per payment methods.

### {{CATEGORY_1_NAME}}

Below are the errors associated with {{CATEGORY_1_NAME}}.

<Accordion title="{{CAT1_ERROR_1_TITLE}}" icon="fa-bug">
  ```json Error Response
  {{CAT1_ERROR_1_JSON}}
  ```

  **Reason:** {{CAT1_ERROR_1_REASON}}

  **Recommended Fix:** {{CAT1_ERROR_1_FIX}}
</Accordion>

<Accordion title="{{CAT1_ERROR_2_TITLE}}" icon="fa-bug">
  ```json Error Response
  {{CAT1_ERROR_2_JSON}}
  ```

  **Reason:** {{CAT1_ERROR_2_REASON}}

  **Recommended Fix:** {{CAT1_ERROR_2_FIX}}
</Accordion>

### {{CATEGORY_2_NAME}}

Below are the errors associated with {{CATEGORY_2_NAME}}.

<Accordion title="{{CAT2_ERROR_1_TITLE}}" icon="fa-bug">
  ```json Error Response
  {{CAT2_ERROR_1_JSON}}
  ```

  **Reason:** {{CAT2_ERROR_1_REASON}}

  **Recommended Fix:** {{CAT2_ERROR_1_FIX}}
</Accordion> -->
