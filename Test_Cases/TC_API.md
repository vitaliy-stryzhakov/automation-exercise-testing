# API Module — Test Cases

**Project:** Automation Exercise  
**Module:** API  
**Test type:** Manual API Testing  
**Test environment:** Windows, Postman  
**Test status:** Completed

**Base URL:** `https://automationexercise.com/api`  
**Source of requirements:** [API List](https://automationexercise.com/api_list)

**Evaluation approach:** The API List describes only the `responseCode` and `message` in the response body. The expected HTTP status is the same as the `responseCode` documented in the API List, which is the standard way to report the result over HTTP. A test case is marked FAIL if the HTTP status differs from the expected one, even when the response body matches the API List. For scenarios not described in the API List, the expected result is based on analogous documented cases and the HTTP standard.

## Test Cases

### TC-API-01 — Get all products list

**Preconditions:**
- The API is available.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/productsList`
- Body: none

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and a list of all products.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- The `products` array contains 34 products.
- Each product has `id`, `name`, `price`, `brand` and `category` (with `usertype` and `category`).
- Blue Top: price `Rs. 500`, brand `Polo`, category Women / Tops. The price matches the UI (see TC-CART-03).

**Status:** PASS

**Note:** The `Content-Type` header is `text/html; charset=utf-8`, although the body is JSON. See API-OBS-01. The price is returned as a string (`Rs. 500`). See API-OBS-02.

---

### TC-API-02 — Send an unsupported request method (POST) to the products list endpoint

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/productsList`
- Body: none

**Expected Result:**
- The HTTP status is 405 Method Not Allowed.
- The response body contains `responseCode` 405 and the message `This request method is not supported.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 405.
- `message`: `This request method is not supported.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not. See the evaluation approach above. The `allow` header is described in API-OBS-03.

---

### TC-API-03 — Get all brands list

**Preconditions:**
- The API is available.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/brandsList`
- Body: none

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and a list of all brands.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- The `brands` array contains 34 entries, each with `id` and `brand`.
- The array contains 8 unique brand names: Polo, H&M, Madame, Mast & Harbour, Babyhug, Allen Solly Junior, Kookie Kids, Biba.
- The brand names match the brands shown in the UI sidebar.

**Status:** PASS

**Note:** The list contains one entry per product, not per brand, so brand names are duplicated. The `id` values match the product ids from `productsList`. See API-OBS-04. The `Content-Type` header is `text/html; charset=utf-8`. See API-OBS-01.

---

### TC-API-04 — Send an unsupported request method (PUT) to the brands list endpoint

**Preconditions:**
- The API is available.

**Request:**
- Method: `PUT`
- URL: `https://automationexercise.com/api/brandsList`
- Body: none

**Expected Result:**
- The HTTP status is 405 Method Not Allowed.
- The response body contains `responseCode` 405 and the message `This request method is not supported.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 405.
- `message`: `This request method is not supported.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not.

---

### TC-API-05 — Search for an existing product

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/searchProduct`
- Body (form-data):
  - `search_product`: `top`

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and a list of the searched products.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- The `products` array contains 14 products with the same structure as in `productsList`.
- The number of products matches the UI search for `top` (see TC-PRODUCTS-10).
- Two of the returned products (ids 18 and 24) do not contain `top` in their names. They belong to the category `Tops & Shirts`.

**Status:** PASS

**Note:** The search matches both the product name and the category. See API-OBS-05.

---

### TC-API-06 — Search without the required parameter

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/searchProduct`
- Body: none (the `search_product` parameter is not sent)

**Expected Result:**
- The HTTP status is 400 Bad Request.
- The response body contains `responseCode` 400 and the message `Bad request, search_product parameter is missing in POST request.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 400.
- `message`: `Bad request, search_product parameter is missing in POST request.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not.

---

### TC-API-07 — Search for a non-existent product

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/searchProduct`
- Body (form-data):
  - `search_product`: `qwertyxyz`

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and an empty `products` list.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- The `products` array is empty (`[]`).
- The result matches the UI behavior (see TC-PRODUCTS-07).

**Status:** PASS

---

### TC-API-08 — Verify login with a non-existent user

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body (form-data):
  - `email`: `qa.nonexistent.user@example.com`
  - `password`: `WrongPass123`

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and the message `User not found!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `User not found!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not.

---

### TC-API-09 — Verify login with a missing email parameter

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body (form-data):
  - `password`: `WrongPass123`
  - The `email` parameter is not sent.

**Expected Result:**
- The HTTP status is 400 Bad Request.
- The response body contains `responseCode` 400 and the message `Bad request, email or password parameter is missing in POST request.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 400.
- `message`: `Bad request, email or password parameter is missing in POST request.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not. The message does not say which parameter is missing. See API-OBS-07.

---

### TC-API-10 — Verify login with valid credentials

**Preconditions:**
- The API is available.
- A registered user account exists.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body (form-data):
  - `email`: Registered test account email (redacted)
  - `password`: Valid password (redacted)

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and the message `User exists!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- `message`: `User exists!`

**Status:** PASS

---

### TC-API-11 — Verify login with a registered email and an incorrect password

**Preconditions:**
- The API is available.
- A registered user account exists.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body (form-data):
  - `email`: Registered test account email (redacted)
  - `password`: `WrongPass123` (incorrect password)

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and the message `User not found!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `User not found!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not. The message is the same as for a non-existent user (TC-API-08), although the user exists. See API-OBS-06.

---

### TC-API-12 — Send an unsupported request method (DELETE) to the verify login endpoint

**Preconditions:**
- The API is available.

**Request:**
- Method: `DELETE`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body: none

**Expected Result:**
- The HTTP status is 405 Method Not Allowed.
- The response body contains `responseCode` 405 and the message `This request method is not supported.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 405.
- `message`: `This request method is not supported.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not.

---

### TC-API-13 — Create an account with valid data

**Preconditions:**
- The API is available.
- The email `qa.api.user.001@example.com` is not registered.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/createAccount`
- Body (form-data): `name`, `email` (`qa.api.user.001@example.com`), `password` (redacted), `title`, `birth_date`, `birth_month`, `birth_year`, `firstname`, `lastname`, `company`, `address1`, `address2`, `country`, `zipcode`, `state`, `city`, `mobile_number`. All values are fictional test data.

**Expected Result:**
- The HTTP status is 201 Created.
- The response body contains `responseCode` 201 and the message `User created!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 201.
- `message`: `User created!`
- Login with the created account in the UI was successful.

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** The response body matches the API List. The HTTP status does not. The account was created successfully. This is the only case where the mismatch occurs on a successful response.

---

### TC-API-14 — Get user details by email

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/getUserDetailByEmail`
- Query parameter: `email` = `qa.api.user.001@example.com`

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and the user details that were sent in TC-API-13.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- The `user` object contains `id`, `name`, `email`, `title`, `birth_day`, `birth_month`, `birth_year`, `first_name`, `last_name`, `company`, `address1`, `address2`, `country`, `state`, `city` and `zipcode`.
- The values match the data sent in TC-API-13.
- The password is not returned.

**Status:** PASS

**Note:** Field names differ from the names used in `createAccount`. See API-OBS-08. The `mobile_number` field is not returned. See API-OBS-09. The `Content-Type` header is `text/html; charset=utf-8`. See API-OBS-01.

---

### TC-API-15 — Update an account with valid data

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `PUT`
- URL: `https://automationexercise.com/api/updateAccount`
- Body (form-data): the same fields as in TC-API-13 except `name`, with changed values:
  - `company`: `Updated Company`
  - `city`: `Updated City`

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and the message `User updated!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- `message`: `User updated!`

**Status:** PASS

**Note:** The saved data is verified in TC-API-16.

---

### TC-API-16 — Get user details after the update

**Preconditions:**
- TC-API-15 was executed.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/getUserDetailByEmail`
- Query parameter: `email` = `qa.api.user.001@example.com`

**Expected Result:**
- The HTTP status is 200 OK.
- `company` is `Updated Company` and `city` is `Updated City`. All other fields are unchanged.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- `company`: `Updated Company`. `city`: `Updated City`.
- All other fields are unchanged.
- The UI (Checkout) shows the updated city and company.

**Status:** PASS

---

### TC-API-17 — Create an account with an existing email

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/createAccount`
- Body (form-data): the same data as in TC-API-13.

**Expected Result:**
- The HTTP status is 400 Bad Request.
- The response body contains `responseCode` 400 and a message that the email already exists.
- The existing account is not changed.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 400.
- `message`: `Email already exists!`
- The existing account data is unchanged in the UI.

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard. The response body is correct. The HTTP status is not.

---

### TC-API-18 — Create an account without a required parameter

**Preconditions:**
- The API is available.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/createAccount`
- Body (form-data): the same data as in TC-API-13, with the email `qa.api.user.002@example.com`. The `name` parameter is not sent.

**Expected Result:**
- The HTTP status is 400 Bad Request.
- The response body contains `responseCode` 400 and a message about the missing parameter.
- The account is not created.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 400.
- `message`: `Bad request, name parameter is missing in POST request.`
- A follow-up `GET /getUserDetailByEmail` for `qa.api.user.002@example.com` returned `responseCode` 404 and `Account not found with this email, try another email!`. The account was not created.

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases (TC-API-06, TC-API-09) and the HTTP standard. The response body is correct. The HTTP status is not.

---

### TC-API-19 — Get user details for a non-existent email

**Preconditions:**
- The API is available.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/getUserDetailByEmail`
- Query parameter: `email` = `qa.nonexistent.user.999@example.com`

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and a message that the account was not found.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `Account not found with this email, try another email!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard. See API-OBS-07 for the message wording.

---

### TC-API-20 — Get user details without the email parameter

**Preconditions:**
- The API is available.

**Request:**
- Method: `GET`
- URL: `https://automationexercise.com/api/getUserDetailByEmail`
- Query parameter: none

**Expected Result:**
- The HTTP status is 400 Bad Request.
- The response body contains `responseCode` 400 and a message about the missing parameter.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 400.
- `message`: `Bad request, email parameter is missing in GET request.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard.

---

### TC-API-21 — Send an unsupported request method (POST) to the get user details endpoint

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/getUserDetailByEmail`
- Query parameter: `email` = `qa.api.user.001@example.com`

**Expected Result:**
- The HTTP status is 405 Method Not Allowed.
- The response body contains `responseCode` 405 and the message `This request method is not supported.`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 405.
- `message`: `This request method is not supported.`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases (TC-API-02, 04, 12) and the HTTP standard.

---

### TC-API-22 — Update a non-existent account

**Preconditions:**
- The API is available.

**Request:**
- Method: `PUT`
- URL: `https://automationexercise.com/api/updateAccount`
- Body (form-data): the same fields and values as in TC-API-15, with the email `qa.nonexistent.user.999@example.com`.

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and a message that the account was not found.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `Account not found!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard.

---

### TC-API-23 — Delete an account with an incorrect password

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `DELETE`
- URL: `https://automationexercise.com/api/deleteAccount`
- Body (form-data):
  - `email`: `qa.api.user.001@example.com`
  - `password`: `WrongPass123` (incorrect password)

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and an error message.
- The account is not deleted.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `Account not found!`
- The account still exists. TC-API-14 returned the same user data.

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard. The message says the account was not found, although it exists. See API-OBS-06.

---

### TC-API-24 — Delete an account with valid credentials

**Preconditions:**
- The API is available.
- The account from TC-API-13 exists.

**Request:**
- Method: `DELETE`
- URL: `https://automationexercise.com/api/deleteAccount`
- Body (form-data):
  - `email`: `qa.api.user.001@example.com`
  - `password`: Valid password (redacted)

**Expected Result:**
- The HTTP status is 200 OK.
- The response body contains `responseCode` 200 and the message `Account deleted!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 200.
- `message`: `Account deleted!`
- Login with this account in the UI is no longer possible.

**Status:** PASS

---

### TC-API-25 — Verify login after the account is deleted

**Preconditions:**
- The account from TC-API-13 was deleted in TC-API-24.

**Request:**
- Method: `POST`
- URL: `https://automationexercise.com/api/verifyLogin`
- Body (form-data):
  - `email`: `qa.api.user.001@example.com`
  - `password`: Password of the deleted account (redacted)

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and the message `User not found!`

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `User not found!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on TC-API-08 and the HTTP standard. The response body is correct. The HTTP status is not.

---

### TC-API-26 — Delete an account that was already deleted

**Preconditions:**
- The account from TC-API-13 was deleted in TC-API-24.

**Request:**
- Method: `DELETE`
- URL: `https://automationexercise.com/api/deleteAccount`
- Body (form-data):
  - `email`: `qa.api.user.001@example.com`
  - `password`: Password of the deleted account (redacted)

**Expected Result:**
- The HTTP status is 404 Not Found.
- The response body contains `responseCode` 404 and a message that the account was not found.

**Actual Result:**
- HTTP status: 200 OK.
- `responseCode` in the body: 404.
- `message`: `Account not found!`

**Status:** FAIL

**Related bug:** BUG-API-01

**Note:** This scenario is not described in the API List. The expected result is based on similar documented cases and the HTTP standard.

---

## API Observations

These observations were identified during API testing. They are not confirmed defects because formal API requirements were not available.

### API-OBS-01 — Content-Type header does not match the response body

**Observation:**
The responses of `GET /productsList`, `POST /productsList`, `GET /brandsList` and `GET /getUserDetailByEmail` have the header `Content-Type: text/html; charset=utf-8`, although the body is JSON. Headers of the other endpoints were not recorded.

**Impact:**
API clients may process the response incorrectly because they rely on `Content-Type` to choose a parser.

**Suggestion:**
Return `Content-Type: application/json`. Check the remaining endpoints to confirm whether this is system-wide.

---

### API-OBS-02 — Price is returned as a string with a currency prefix

**Observation:**
The `price` field is returned as a string (for example, `"Rs. 500"`) instead of a number.

**Impact:**
Clients must parse the string before using the price in calculations.

**Suggestion:**
Consider returning the price as a number and the currency as a separate field.

---

### API-OBS-03 — The allow header does not reflect the supported methods

**Observation:**
The `allow` header lists `POST`, `PUT` and `DELETE` for `/productsList` and `/brandsList`, while the API List describes only `GET` for both endpoints. The order of methods differs between responses.

**Impact:**
The header may mislead API clients about which methods are available.

**Suggestion:**
Return only the methods that the endpoint actually supports.

---

### API-OBS-04 — Brands list contains duplicates and uses product ids

**Observation:**
`GET /brandsList` returns 34 entries for 8 unique brands. Brand names are repeated (for example, Madame and Polo), and the `id` values are the same as the product ids from `productsList`, including the gaps in numbering.

**Impact:**
Clients that expect a list of unique brands must remove duplicates themselves. The `id` cannot be used as a brand identifier.

**Suggestion:**
Return each brand once with its own unique id, or rename the endpoint to reflect that it returns product-brand pairs.

---

### API-OBS-05 — Product search matches both the name and the category

**Observation:**
`POST /searchProduct` with `search_product` = `top` returned 14 products. Two of them (Little Girls Mr. Panda Shirt and Colour Blocked Shirt – Sky Blue) do not contain `top` in their names and were found by the category `Tops & Shirts`. The UI search returns the same 14 products.

**Impact:**
Users and API clients may not expect results that do not match the product name.

**Suggestion:**
Describe the search rules in the API documentation, or limit the search to product names.

---

### API-OBS-06 — "Not found" messages are returned for an existing account with an incorrect password

**Observation:**
`POST /verifyLogin` (TC-API-11) returns `User not found!`, and `DELETE /deleteAccount` (TC-API-23) returns `Account not found!` when the email exists and only the password is incorrect.

**Impact:**
The messages are inaccurate when the account exists. In the UI, the message `Your email or password is incorrect!` describes both cases correctly.

**Suggestion:**
Use a message that covers both cases, for example, `Invalid email or password`.

---

### API-OBS-07 — Error messages are inconsistent between endpoints

**Observation:**
The same situations are described with different wording on different endpoints.

| Situation | Endpoint | Message |
|---|---|---|
| Account does not exist | `verifyLogin` | `User not found!` |
| Account does not exist | `getUserDetailByEmail` | `Account not found with this email, try another email!` |
| Account does not exist | `updateAccount`, `deleteAccount` | `Account not found!` |
| Missing parameter | `searchProduct`, `createAccount`, `getUserDetailByEmail` | `Bad request, <parameter> parameter is missing in <METHOD> request.` (names the parameter) |
| Missing parameter | `verifyLogin` | `Bad request, email or password parameter is missing in POST request.` (does not name the parameter) |

**Impact:**
Clients cannot handle errors with a single rule. In `verifyLogin`, the client cannot tell which parameter is missing.

**Suggestion:**
Use a unified message format for the same type of error.

---

### API-OBS-08 — Field names differ between createAccount and getUserDetailByEmail

**Observation:**
The names of the same fields are different in the request and in the response: `birth_date` and `birth_day`, `firstname` and `first_name`, `lastname` and `last_name`.

**Impact:**
Clients must map field names between requests and responses.

**Suggestion:**
Use the same field names in all endpoints.

---

### API-OBS-09 — mobile_number is saved but not returned by getUserDetailByEmail

**Observation:**
The `mobile_number` value sent in `createAccount` is shown in the UI (Checkout), but `GET /getUserDetailByEmail` does not return this field.

**Impact:**
API clients cannot read the saved phone number.

**Suggestion:**
Include `mobile_number` in the response or document that it is not returned.

---

## Test Execution Summary

| Result | Count |
|---|---:|
| PASS | 9 |
| FAIL | 17 |
| Total | 26 |

**Coverage:**
- Tested: `productsList`, `brandsList`, `searchProduct`, `verifyLogin`, `createAccount`, `getUserDetailByEmail`, `updateAccount`, `deleteAccount`.
- Account lifecycle: create, read, update, read after update, delete, login after deletion.

**Additional findings:**
- 1 confirmed issue (the HTTP status is always 200 and does not match the `responseCode`), documented in a separate bug report: BUG-API-01. All 17 failed test cases are caused by this issue.
- 9 API observations recorded for further review.

**Conclusion:** The API was tested for successful requests, missing parameters, unsupported methods, non-existent accounts and the full account lifecycle. Response bodies match the API List and the data is consistent with the UI. The main issue is that the HTTP status is always 200, so errors are visible only in the response body. Not covered: authorization rules, performance and security, which are out of scope.