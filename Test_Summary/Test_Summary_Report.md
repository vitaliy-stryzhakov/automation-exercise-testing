# Test Summary Report — Automation Exercise

**Project:** Automation Exercise  
**Document type:** Test Summary Report  
**Test type:** Manual Functional Testing, Manual API Testing  
**Test environment:** Windows, Microsoft Edge, Postman  
**Tester:** Vitaliy Stryzhakov  
**Report date:** 2026-12-01

## 1. Overview

Manual testing of the [Automation Exercise](https://automationexercise.com/) website was performed to verify the main user functionality, identify defects and document the results. This report summarizes the execution results for all modules listed in the [Test Plan](../Test_Plan/Test_Plan.md).

All planned test cases were executed. 68 test cases were run, 46 passed and 22 failed. The 22 failed test cases are caused by 3 defects.

## 2. Scope

**Tested:**
- Login and Logout
- Shopping Cart
- Products (list, details, search, categories and brands, reviews)
- API (products, brands, product search, user login and account management)

**Not tested:**
- Signup (UI), Checkout and Payment (successful payment was not tested), Contact Us, Subscription
- Other browsers and mobile devices
- API authorization rules
- Automated, performance and security testing (out of scope)

## 3. Execution Results

| Module | Test cases file | Total | PASS | FAIL | Pass rate |
|---|---|---:|---:|---:|---:|
| Login and Logout | [TC_LOGIN.md](../Test_Cases/TC_LOGIN.md) | 8 | 7 | 1 | 87.5% |
| Cart | [TC_CART.md](../Test_Cases/TC_CART.md) | 16 | 12 | 4 | 75.0% |
| Products | [TC_PRODUCTS.md](../Test_Cases/TC_PRODUCTS.md) | 18 | 18 | 0 | 100% |
| API | [TC_API.md](../Test_Cases/TC_API.md) | 26 | 9 | 17 | 34.6% |
| **Total** | | **68** | **46** | **22** | **67.6%** |

The pass rate should be read together with the defects section. The low API pass rate is caused by one defect: 17 of 17 failed API test cases have the same root cause (BUG-API-01). The response bodies in these test cases matched the API List, and only the HTTP status differed.

## 4. Defects

| ID | Title | Module | Severity | Priority | Status | Failed test cases |
|---|---|---|---|---|---|---:|
| [BUG-CART-01](../Bug_Reports/BUG_CART_01.md) | Application accepts zero and negative product quantities | Cart | Major (provisional) | High (provisional) | New | 4 |
| [BUG-API-01](../Bug_Reports/BUG_API_01.md) | API always returns HTTP 200 OK regardless of the responseCode | API | Minor (provisional) | Medium (provisional) | New | 17 |
| [BUG-LOGIN-01](../Bug_Reports/BUG_LOGIN_01.md) | Password visibility icon disappears after the Password field loses focus | Login | Minor (provisional) | Low (provisional) | New | 1 |

**Failed test cases by defect:**
- BUG-CART-01: TC-CART-10, 11, 12, 13.
- BUG-API-01: TC-API-02, 04, 06, 08, 09, 11, 12, 13, 17, 18, 19, 20, 21, 22, 23, 25, 26.
- BUG-LOGIN-01: TC-LOGIN-08.

No failed test case is left without a defect report.

## 5. Observations

Observations are not confirmed defects because formal UI and API requirements were not available.

| Area | Count | Details |
|---|---:|---|
| Cart (UI) | 2 | UI-OBS-01, 02 in [TC_CART.md](../Test_Cases/TC_CART.md) |
| Products (UI) | 4 | UI-OBS-01 to 04 in [TC_PRODUCTS.md](../Test_Cases/TC_PRODUCTS.md) |
| API | 9 | API-OBS-01 to 09 in [TC_API.md](../Test_Cases/TC_API.md) |
| **Total** | **15** | |

The most notable observations:
- **API-OBS-01:** `Content-Type` is `text/html` although the body is JSON.
- **API-OBS-06:** "not found" messages are returned for an existing account with an incorrect password.
- **API-OBS-07:** error messages are inconsistent between endpoints.
- **Products UI-OBS-01 to 03:** the hover overlay on product cards covers the image and the Add to cart button, and the product page opens only through the small View Product link.

## 6. Quality Assessment

| Area | Assessment |
|---|---|
| Login and Logout | Authentication, validation and logout work as expected. One minor usability issue with the password visibility icon. |
| Cart | Adding, removing, subtotals and persistence work correctly. Invalid quantities (zero and negative) are accepted and reach the payment form. |
| Products | No functional defects. Usability concerns are recorded as UI observations. |
| API | Response bodies match the API List and the data is consistent with the UI. The account lifecycle (create, read, update, delete) works correctly. The HTTP status does not reflect the result. |

## 7. Limitations and Risks

- Testing was performed in one browser (Microsoft Edge) on Windows.
- Severity and priority are provisional because no formal requirements were available.
- Order placement was not completed: no payment details were entered or submitted.
- The expected HTTP status in API test cases is based on the HTTP standard. The API List describes only the `responseCode` and `message` in the response body. Scenarios not described in the API List (TC-API-17 to 23, 25, 26) use expectations based on analogous documented cases.
- `Content-Type` headers were recorded for three API endpoints only (`productsList`, `brandsList`, `getUserDetailByEmail`).
- API authorization, performance and security were not tested.

## 8. Conclusion and Recommendations

The website's main user flows work as expected, and the server rejects invalid input without changing data. The main risk is BUG-CART-01: invalid quantities can be added to the cart, produce negative totals and reach the payment form. The validation check for a positive quantity appears to be missing, because other invalid values (letters, decimals, empty) are handled.

**Recommendations:**
1. Fix BUG-CART-01 first and add validation for quantity values in the cart and at checkout.
2. Fix BUG-API-01: return HTTP statuses that match the `responseCode` (201, 400, 404, 405), or document the current behavior in the API List.
3. Fix BUG-LOGIN-01.
4. Review the UI and API observations, starting with the product card overlay and the inconsistent error messages.
5. After fixes, perform retesting of all 22 failed test cases and regression testing of the Cart and API modules.
6. Extend coverage to Signup, Checkout and Payment, Contact Us, other browsers and mobile view.