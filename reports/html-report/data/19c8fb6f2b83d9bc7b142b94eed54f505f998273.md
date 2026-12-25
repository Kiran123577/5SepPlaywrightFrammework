# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CartPageTest\cart.spec.js >> Cart Module @regression >> TC_CART_05: product price is correct in cart
- Location: tests\CartPageTest\cart.spec.js:79:3

# Error details

```
Error: expect(received).toContain(expected) // indexOf

Expected value: 29.99
Received array: []
```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic [ref=e4]:
    - banner [ref=e5]:
      - generic [ref=e6]:
        - generic [ref=e7]:
          - button "Open Menu" [ref=e8] [cursor=pointer]
          - img "Open Menu" [ref=e9]
        - generic [ref=e10]: Swag Labs
        - button "Cart, 1 items" [ref=e13]:
          - generic [ref=e14]: "1"
      - generic [ref=e15]: Your Cart
    - main [ref=e17]:
      - generic [ref=e18]:
        - generic [ref=e19]:
          - generic [ref=e20]: QTY
          - generic [ref=e21]: Description
          - generic [ref=e22]:
            - generic [ref=e23]: "1"
            - generic [ref=e24]:
              - button "View details for Sauce Labs Backpack" [ref=e25]:
                - generic [ref=e26]: Sauce Labs Backpack
              - generic [ref=e27]: carry.allTheThings() with the sleek, streamlined Sly Pack that melds uncompromising style with unequaled laptop and tablet protection.
              - generic [ref=e28]:
                - generic [ref=e29]: $29.99
                - button "Remove" [ref=e30] [cursor=pointer]
        - generic [ref=e31]:
          - button "Continue Shopping" [ref=e32] [cursor=pointer]
          - button "Checkout" [ref=e33] [cursor=pointer]
  - contentinfo [ref=e34]:
    - list [ref=e35]:
      - listitem [ref=e36]:
        - link "X" [ref=e37]:
          - /url: https://x.com/saucelabs
      - listitem [ref=e38]:
        - link "Facebook" [ref=e39]:
          - /url: https://www.facebook.com/saucelabs
      - listitem [ref=e40]:
        - link "LinkedIn" [ref=e41]:
          - /url: https://www.linkedin.com/company/sauce-labs/
    - generic [ref=e42]: © 2026 Sauce Labs. All Rights Reserved. Terms of Service | Privacy Policy
```

# Test source

```ts
  1   | import { test, expect } from "../../fixtures/baseFixture.js";
  2   | import { TITLES } from "../../utils/constants/constants.js";
  3   | 
  4   | test.describe("Cart Module @regression", () => {
  5   |   test.beforeEach(async ({ loggedInPage }) => {
  6   |     void loggedInPage;
  7   |   });
  8   | 
  9   |   test("TC_CART_01: cart badge reflects number of added items @smoke", async ({
  10  |     inventoryPage,
  11  |     cartPage,
  12  |   }) => {
  13  |     await inventoryPage.addMultipleProducts([
  14  |       "Sauce Labs Backpack",
  15  |       "Sauce Labs Bike Light",
  16  |     ]);
  17  |     await inventoryPage.goToCart();
  18  |     expect(await cartPage.getCartCount()).toBe(2);
  19  |   });
  20  | 
  21  |   // test("TC_CART_02: added items appear in the cart", async ({
  22  |   //   inventoryPage,
  23  |   //   cartPage,
  24  |   // }) => {
  25  |   //   await inventoryPage.addMultipleProducts([
  26  |   //     "Sauce Labs Backpack",
  27  |   //     "Sauce Labs Bike Light",
  28  |   //   ]);
  29  | 
  30  |   //   await inventoryPage.goToCart();
  31  |   //   const names = await cartPage.getCartItemNames();
  32  |   //   expect(names).toContain("Sauce Labs Backpack");
  33  |   //   expect(names).toContain("Sauce Labs Bike Light");
  34  |   //   expect(await cartPage.getItemCount()).toBe(2);
  35  |   // });
  36  | 
  37  |   test("TC_CART_02: added items appear in the cart", async ({
  38  |     inventoryPage,
  39  |     cartPage,
  40  | }) => {
  41  | 
  42  |     await inventoryPage.addMultipleProducts([
  43  |         "Sauce Labs Backpack",
  44  |         "Sauce Labs Bike Light",
  45  |     ]);
  46  | 
  47  |     await inventoryPage.goToCart();
  48  | 
  49  |     const names = cartPage.cartItemNames;
  50  | 
  51  |     await expect(names).toHaveText([
  52  |         "Sauce Labs Backpack",
  53  |         "Sauce Labs Bike Light"
  54  |     ]);
  55  | 
  56  |     await expect(cartPage.cartItems).toHaveCount(2);
  57  | 
  58  | });
  59  | 
  60  |   test("TC_CART_03: cart page title is correct", async ({
  61  |     inventoryPage,
  62  |     cartPage,
  63  |   }) => {
  64  |     await inventoryPage.goToCart();
  65  |     await expect(cartPage.pageTitle).toHaveText(TITLES.YOUR_CART);
  66  |   });
  67  | 
  68  |   test("TC_CART_04: remove item from the cart page", async ({
  69  |     inventoryPage,
  70  |     cartPage,
  71  |   }) => {
  72  |     await inventoryPage.addProductToCart("Sauce Labs Backpack");
  73  |     await inventoryPage.goToCart();
  74  |     await expect(cartPage.cartItems).toHaveCount(1);
  75  |     await cartPage.removeItem("Sauce Labs Backpack");
  76  |     await expect(cartPage.cartItems).toHaveCount(0);
  77  |   });
  78  | 
  79  |   test("TC_CART_05: product price is correct in cart", async ({
  80  |     inventoryPage,
  81  |     cartPage,
  82  |   }) => {
  83  |     await inventoryPage.addProductToCart("Sauce Labs Backpack");
  84  |     await inventoryPage.goToCart();
  85  |     const prices = await cartPage.getCartItemPrices();
> 86  |     expect(prices).toContain(29.99);
      |                    ^ Error: expect(received).toContain(expected) // indexOf
  87  |   });
  88  | 
  89  |   test("TC_CART_06: continue shopping returns to inventory", async ({
  90  |     inventoryPage,
  91  |     cartPage,
  92  |   }) => {
  93  |     await inventoryPage.goToCart();
  94  |     await cartPage.continueShopping();
  95  |     expect(await inventoryPage.isLoaded()).toBeTruthy();
  96  |   });
  97  | 
  98  |   test("TC_CART_07: items persist after continue shopping", async ({
  99  |     inventoryPage,
  100 |     cartPage,
  101 |   }) => {
  102 |     await inventoryPage.addProductToCart("Sauce Labs Backpack");
  103 |     await inventoryPage.goToCart();
  104 |     await cartPage.continueShopping();
  105 |     expect(await inventoryPage.getCartCount()).toBe(1);
  106 |   });
  107 | 
  108 |   test("TC_CART_08: checkout button navigates to checkout step one", async ({
  109 |     inventoryPage,
  110 |     cartPage,
  111 |     checkoutPage,
  112 |   }) => {
  113 |     await inventoryPage.addProductToCart("Sauce Labs Backpack");
  114 |     await inventoryPage.goToCart();
  115 |     await cartPage.proceedToCheckout();
  116 |     await expect(checkoutPage.pageTitle).toHaveText(TITLES.CHECKOUT_INFO);
  117 |   });
  118 | 
  119 |   test("TC_CART_09: checkout button navigates to checkout step one", async ({
  120 |     inventoryPage,
  121 |     cartPage,
  122 |     checkoutPage,
  123 |   }) => {
  124 |     await inventoryPage.addProductToCart("Sauce Labs Backpack");
  125 |     await inventoryPage.goToCart();
  126 |     await cartPage.proceedToCheckout();
  127 |     await expect(checkoutPage.pageTitle).toHaveText(TITLES.CHECKOUT_INFO);
  128 | 
  129 |     await expect(checkoutPage.pageTitle).toHaveText(TITLES.CHECKOUT_INFO);
  130 |   });
  131 | });
  132 | 
  133 | //retries: 2
  134 | 
  135 | // Execution failed: Failed
  136 | // rexecute the tests. - pass
  137 | 
  138 | //selenium webdriver
  139 | //ITestAnalyzer
  140 | 
```