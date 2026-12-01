# BUG-API-01 — API always returns HTTP 200 OK regardless of the responseCode

**Project:** Automation Exercise  
**Module:** API  
**Severity:** Minor (provisional)  
**Priority:** Medium (provisional)  
**Status:** New  
**Environment:** Windows, Postman  
**Related test cases:** TC-API-02, TC-API-04, TC-API-06, TC-API-08, TC-API-09, TC-API-11, TC-API-12, TC-API-13, TC-API-17, TC-API-18, TC-API-19, TC-API-20, TC-API-21, TC-API-22, TC-API-23, TC-API-25, TC-API-26

## Description

The API returns HTTP status 200 OK for every request. The real result is reported only in the `responseCode` field of the response body. This applies to error responses (400, 404, 405) and to the successful creation of an account (201).

The behavior was reproduced on all eight tested endpoints: `productsList`, `brandsList`, `searchProduct`, `verifyLogin`, `createAccount`, `getUserDetailByEmail`, `updateAccount` and `deleteAccount`.

## Preconditions

- The API is available.

## Steps to Reproduce

### Scenario 1 — Unsupported request method

1. Create a `POST` request to `https://automationexercise.com/api/productsList`.
2. Do not add a request body.
3. Send the request.
4. Compare the HTTP status with the `responseCode` in the response body.

### Scenario 2 — Missing required parameter

1. Create a `POST` request to `https://automationexercise.com/api/searchProduct`.
2. Do not add the `search_product` parameter.
3. Send the request.
4. Compare the HTTP status with the `responseCode` in the response body.

### Scenario 3 — Invalid credentials

1. Create a `POST` request to `https://automationexercise.com/api/verifyLogin`.
2. In the form-data body, add `email` = `qa.nonexistent.user@example.com` and `password` = `WrongPass123`.
3. Send the request.
4. Compare the HTTP status with the `responseCode` in the response body.

### Scenario 4 — Successful account creation

1. Create a `POST` request to `https://automationexercise.com/api/createAccount`.
2. In the form-data body, add all required fields with fictional test data and an unregistered email.
3. Send the request.
4. Compare the HTTP status with the `responseCode` in the response body.

## Expected Result

The HTTP status matches the `responseCode` in the response body:

- Scenario 1: 405 Method Not Allowed.
- Scenario 2: 400 Bad Request.
- Scenario 3: 404 Not Found.
- Scenario 4: 201 Created.

The response body contains the `responseCode` and `message` described in the API List.

## Actual Result

In all scenarios, the HTTP status is 200 OK. The response bodies match the API List:

| Scenario | HTTP status | `responseCode` | `message` |
|---|---|---:|---|
| 1 | 200 OK | 405 | This request method is not supported. |
| 2 | 200 OK | 400 | Bad request, search_product parameter is missing in POST request. |
| 3 | 200 OK | 404 | User not found! |
| 4 | 200 OK | 201 | User created! |

## Additional Evidence

| Test case | Request | HTTP status | `responseCode` |
|---|---|---:|---:|
| TC-API-02 | `POST /productsList` | 200 | 405 |
| TC-API-04 | `PUT /brandsList` | 200 | 405 |
| TC-API-06 | `POST /searchProduct` without parameter | 200 | 400 |
| TC-API-08 | `POST /verifyLogin`, non-existent user | 200 | 404 |
| TC-API-09 | `POST /verifyLogin` without `email` | 200 | 400 |
| TC-API-11 | `POST /verifyLogin`, incorrect password | 200 | 404 |
| TC-API-12 | `DELETE /verifyLogin` | 200 | 405 |
| TC-API-13 | `POST /createAccount`, valid data | 200 | 201 |
| TC-API-17 | `POST /createAccount`, existing email | 200 | 400 |
| TC-API-18 | `POST /createAccount` without `name` | 200 | 400 |
| TC-API-19 | `GET /getUserDetailByEmail`, non-existent email | 200 | 404 |
| TC-API-20 | `GET /getUserDetailByEmail` without `email` | 200 | 400 |
| TC-API-21 | `POST /getUserDetailByEmail` | 200 | 405 |
| TC-API-22 | `PUT /updateAccount`, non-existent user | 200 | 404 |
| TC-API-23 | `DELETE /deleteAccount`, incorrect password | 200 | 404 |
| TC-API-25 | `POST /verifyLogin` after deletion | 200 | 404 |
| TC-API-26 | `DELETE /deleteAccount`, already deleted | 200 | 404 |

For requests where the expected `responseCode` is 200 (TC-API-01, 03, 05, 07, 10, 14, 15, 16, 24), the HTTP status and the `responseCode` match, so the mismatch is visible only for codes other than 200.

The server behavior itself is correct: invalid requests are rejected and do not change data (for example, TC-API-17 did not overwrite the existing account, and TC-API-23 did not delete it).

## Severity and Priority Notes

Severity and priority are provisional because the API List describes only the `responseCode` and `message` in the response body and does not explicitly require a matching HTTP status.

The issue does not affect users of the website. However, it is systemic: HTTP clients, monitoring tools and automated checks that rely on the HTTP status treat failed requests as successful, and clients must parse the response body to detect errors. This is why the priority is higher than in a single-endpoint issue.