# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: InventoryPageTest\Inventory.spec.js >> Inventory / Products Module @regression >> TC_INV_02: every product has a name, price and image
- Location: tests\InventoryPageTest\Inventory.spec.js:26:3

# Error details

```
Test timeout of 60000ms exceeded while running "beforeEach" hook.
```

# Test source

```ts
  1   | import { test, expect } from "../../fixtures/baseFixture.js";
  2   | import productsData from "../../test-data/inventory/products.json" with { type: "json" };
  3   | import { SORT_OPTIONS, TITLES } from "../../utils/constants/constants.js";
  4   | import { logger } from "../../utils/logging/logger.js";
  5   | 
  6   | //JIRA
  7   | test.describe("Inventory / Products Module @regression", () => {
  8   |   // All tests here need an authenticated session
> 9   |   test.beforeEach(async ({ loggedInPage }) => {
      |        ^ Test timeout of 60000ms exceeded while running "beforeEach" hook.
  10  |     // loggedInPage fixture already logs in and lands on inventory page
  11  |     void loggedInPage;
  12  |   });
  13  | 
  14  |   test("TC_INV_01: inventory page title and product count @smoke", async ({
  15  |     inventoryPage,
  16  |   }) => {
  17  |     const expectedProductCount = productsData.products.length;
  18  |     logger.info("Starting inventory page title and product count verification");
  19  |     await expect(inventoryPage.pageTitle).toHaveText(TITLES.PRODUCTS);
  20  |     expect(await inventoryPage.getProductCount()).toBe(expectedProductCount);
  21  |     logger.info(
  22  |       `Verified inventory title "${TITLES.PRODUCTS}" and product count ${expectedProductCount}`,
  23  |     );
  24  |   });
  25  | 
  26  |   test("TC_INV_02: every product has a name, price and image", async ({
  27  |     inventoryPage,
  28  |   }) => {
  29  |     logger.info("Starting inventory product elements verification");
  30  |     const count = await inventoryPage.getProductCount();
  31  |     expect(await inventoryPage.count(inventoryPage.itemNames)).toBe(count);
  32  |     expect(await inventoryPage.count(inventoryPage.itemPrices)).toBe(count);
  33  |     expect(await inventoryPage.count(inventoryPage.itemImages)).toBe(count);
  34  |     logger.info(`Verified names, prices, and images for ${count} products`);
  35  |   });
  36  | 
  37  | //   test("TC_INV_02: every product has a name, price and image", async ({
  38  | //     inventoryPage
  39  | // }) => {
  40  | 
  41  | //     const count = await inventoryPage.getProductCount();
  42  | 
  43  | //     await expect(inventoryPage.itemNames).toHaveCount(count);
  44  | //     await expect(inventoryPage.itemPrices).toHaveCount(count);
  45  | //     await expect(inventoryPage.itemImages).toHaveCount(count);
  46  | 
  47  | //     logger.info(`Verified names, prices, and images for ${count} products`);
  48  | // });
  49  | 
  50  | 
  51  | 
  52  | 
  53  |   // test("TC_INV_03: all expected product names are present", async ({
  54  |   //   inventoryPage,
  55  |   // }) => {
  56  |   //   logger.info("Starting expected inventory product names verification");
  57  |   //   const names = await inventoryPage.getProductNames();
  58  |   //   const expectedNames = productsData.products.map((p) => p.name);
  59  |   //   await expect(names.sort()).toEqual(expectedNames.sort());
  60  |   //   logger.info(`Verified ${names.length} expected product names`);
  61  |   // });
  62  | 
  63  |   // test("TC_INV_04: sort products Name A to Z @smoke", async ({
  64  |   //   inventoryPage,
  65  |   // }) => {
  66  |   //   logger.info("Starting name A to Z sorting verification");
  67  |   //   await inventoryPage.sortBy(SORT_OPTIONS.NAME_A_TO_Z);
  68  |   //   const names = await inventoryPage.getProductNames();
  69  |   //   const sorted = [...names].sort((a, b) => a.localeCompare(b));
  70  |   //   expect(names).toEqual(sorted);
  71  |   //   logger.info(`Verified name A to Z sorting: ${names.join(", ")}`);
  72  |   // });
  73  | 
  74  |   // test("TC_INV_05: sort products Name Z to A", async ({ inventoryPage }) => {
  75  |   //   logger.info("Starting name Z to A sorting verification");
  76  |   //   await inventoryPage.sortBy(SORT_OPTIONS.NAME_Z_TO_A);
  77  |   //   const names = await inventoryPage.getProductNames();
  78  |   //   const sorted = [...names].sort((a, b) => b.localeCompare(a));
  79  |   //   expect(names).toEqual(sorted);
  80  |   //   logger.info(`Verified name Z to A sorting: ${names.join(", ")}`);
  81  |   // });
  82  | 
  83  |   // test("TC_INV_06: sort products Price low to high", async ({
  84  |   //   inventoryPage,
  85  |   // }) => {
  86  |   //   logger.info("Starting price low to high sorting verification");
  87  |   //   await inventoryPage.sortBy(SORT_OPTIONS.PRICE_LOW_TO_HIGH);
  88  |   //   const prices = await inventoryPage.getProductPrices();
  89  |   //   const sorted = [...prices].sort((a, b) => a - b);
  90  |   //   expect(prices).toEqual(sorted);
  91  |   //   logger.info(`Verified low to high price sorting: ${prices.join(", ")}`);
  92  |   // });
  93  | 
  94  |   // test("TC_INV_07: sort products Price high to low", async ({
  95  |   //   inventoryPage,
  96  |   // }) => {
  97  |   //   logger.info("Starting price high to low sorting verification");
  98  |   //   await inventoryPage.sortBy(SORT_OPTIONS.PRICE_HIGH_TO_LOW);
  99  |   //   const prices = await inventoryPage.getProductPrices();
  100 |   //   const sorted = [...prices].sort((a, b) => b - a);
  101 |   //   expect(prices).toEqual(sorted);
  102 |   //   logger.info(`Verified high to low price sorting: ${prices.join(", ")}`);
  103 |   // });
  104 | 
  105 |   // test("TC_INV_08: add single product updates cart badge @smoke", async ({
  106 |   //   inventoryPage,
  107 |   // }) => {
  108 |   //   logger.info("Starting add single product to cart verification");
  109 |   //   const productName = productsData.singleProductName;
```