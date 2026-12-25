# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\purchaseScenarios.spec.js >> Purchase scenarios @e2e @regression >> TC_E2E_03: reset the cart and complete a fresh purchase
- Location: tests\E2E\purchaseScenarios.spec.js:43:3

# Error details

```
TimeoutError: locator.fill: Timeout 15000ms exceeded.
Call log:
  - waiting for getByPlaceholder('Zip/Postal Code')

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic [ref=e4]:
    - banner [ref=e5]:
      - generic [ref=e6]:
        - generic:
          - generic:
            - generic [ref=e7]:
              - button "Open Menu" [ref=e8] [cursor=pointer]
              - img "Open Menu" [ref=e9]
            - text: Close Menu
        - generic [ref=e10]: Swag Labs
        - button "Cart, 1 items" [ref=e13]:
          - generic [ref=e14]: "1"
      - generic [ref=e15]: "Checkout: Your Information"
    - main [ref=e17]:
      - form "Checkout information" [ref=e19]:
        - generic [ref=e20]:
          - textbox "First Name" [ref=e22]: Jane
          - textbox "Last Name" [active] [ref=e24]: Doe
          - textbox "Zip/Postal Code" [ref=e26]
        - generic [ref=e28]:
          - button "Cancel" [ref=e29] [cursor=pointer]
          - button "Continue" [ref=e30] [cursor=pointer]
  - contentinfo [ref=e31]:
    - list [ref=e32]:
      - listitem [ref=e33]:
        - link "X" [ref=e34] [cursor=pointer]:
          - /url: https://x.com/saucelabs
      - listitem [ref=e35]:
        - link "Facebook" [ref=e36] [cursor=pointer]:
          - /url: https://www.facebook.com/saucelabs
      - listitem [ref=e37]:
        - link "LinkedIn" [ref=e38] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/sauce-labs/
    - generic [ref=e39]: © 2026 Sauce Labs. All Rights Reserved. Terms of Service | Privacy Policy
```

# Test source

```ts
  86  |   }
  87  | 
  88  |   /**
  89  |    * Type text character-by-character (simulates real typing).
  90  |    * @param {string|import('@playwright/test').Locator} locator
  91  |    * @param {string} text
  92  |    * @param {number} delay ms between keystrokes
  93  |    */
  94  |   async type(locator, text, delay = 50) {
  95  |     await this._resolve(locator).pressSequentially(text, { delay });
  96  |     logger.info(`Typed text into: ${this._describe(locator)}`);
  97  |   }
  98  | 
  99  |   /**
  100 |    * Clear an input field.
  101 |    * @param {string|import('@playwright/test').Locator} locator
  102 |    */
  103 |   async clear(locator) {
  104 |     await this._resolve(locator).clear();
  105 |     logger.info(`Cleared field: ${this._describe(locator)}`);
  106 |   }
  107 | 
  108 |   /**
  109 |    * Press a keyboard key on an element (e.g. 'Enter', 'Tab').
  110 |    * @param {string|import('@playwright/test').Locator} locator
  111 |    * @param {string} key
  112 |    */
  113 |   async pressKey(locator, key) {
  114 |     await this._resolve(locator).press(key);
  115 |     logger.info(`Pressed ${key} on: ${this._describe(locator)}`);
  116 |   }
  117 | 
  118 |   /**
  119 |    * Hover over an element.
  120 |    * @param {string|import('@playwright/test').Locator} locator
  121 |    */
  122 |   async hover(locator) {
  123 |     await this._resolve(locator).hover();
  124 |     logger.info(`Hovered over: ${this._describe(locator)}`);
  125 |   }
  126 | 
  127 |   /**
  128 |    * Drag one element and drop it onto another.
  129 |    * @param {string|import('@playwright/test').Locator} source
  130 |    * @param {string|import('@playwright/test').Locator} target
  131 |    */
  132 |   async dragAndDrop(source, target) {
  133 |     await this._resolve(source).dragTo(this._resolve(target));
  134 |     logger.info(
  135 |       `Dragged ${this._describe(source)} to ${this._describe(target)}`,
  136 |     );
  137 |   }
  138 | 
  139 |   /* ===== CHECKBOX / RADIO ===== */
  140 | 
  141 |   /** Check a checkbox/radio if not already checked. */
  142 |   async check(locator) {
  143 |     await this._resolve(locator).check();
  144 |     logger.info(`Checked: ${this._describe(locator)}`);
  145 |   }
  146 | 
  147 |   /** Uncheck a checkbox if checked. */
  148 |   async uncheck(locator) {
  149 |     await this._resolve(locator).uncheck();
  150 |     logger.info(`Unchecked: ${this._describe(locator)}`);
  151 |   }
  152 | 
  153 |   /** Whether a checkbox/radio is checked. */
  154 |   async isChecked(locator) {
  155 |     return this._resolve(locator).isChecked();
  156 |   }
  157 | 
  158 |   /* ===== FILE UPLOAD ===== */
  159 | 
  160 |   /**
  161 |    * Upload one or more files to a file input.
  162 |    * @param {string|import('@playwright/test').Locator} locator
  163 |    * @param {string|string[]} filePaths
  164 |    */
  165 |   async uploadFile(locator, filePaths) {
  166 |     await this._resolve(locator).setInputFiles(filePaths);
  167 |     const count = Array.isArray(filePaths) ? filePaths.length : 1;
  168 |     logger.info(`Uploaded ${count} file(s) to: ${this._describe(locator)}`);
  169 |   }
  170 | 
  171 |   /**
  172 |    * Type text into an input field.
  173 |    * @param {string|import('@playwright/test').Locator} locator
  174 |    * @param {string} text
  175 |    */
  176 |   // async fill(locator, text) {
  177 |   //   const element = this._resolve(locator);
  178 |   //   await element.waitFor({ state: "visible" });
  179 |   //   await element.fill(text);
  180 |   //   logger.info(`Filled field: ${this._describe(locator)}`);
  181 |   // }
  182 | 
  183 |   async fill(locator, text) {
  184 | 
  185 |     const element = this._resolve(locator);
> 186 |     await element.fill(text);
      |                   ^ TimeoutError: locator.fill: Timeout 15000ms exceeded.
  187 |     logger.info(`Filled field: ${this._describe(locator)}`);
  188 | }
  189 | 
  190 |   /**
  191 |    * Get trimmed inner text of an element.
  192 |    * @param {string|import('@playwright/test').Locator} locator
  193 |    * @returns {Promise<string>}
  194 |    */
  195 |   async getText(locator) {
  196 |     const element = this._resolve(locator);
  197 |     await element.waitFor({ state: "visible" });
  198 |     const text = (await element.innerText()).trim();
  199 |     logger.debug(`Read text from ${this._describe(locator)}: ${text}`);
  200 |     return text;
  201 |   }
  202 | 
  203 |   /**
  204 |    * Get inner text for every element matching the locator.
  205 |    * @param {string|import('@playwright/test').Locator} locator
  206 |    * @returns {Promise<string[]>}
  207 |    */
  208 |   async getAllTexts(locator) {
  209 |     const element = this._resolve(locator);
  210 |     return (await element.allInnerTexts()).map((t) => t.trim());
  211 |   }
  212 | 
  213 |   /** Get the value of an input/textarea/select. */
  214 |   async getValue(locator) {
  215 |     return this._resolve(locator).inputValue();
  216 |   }
  217 | 
  218 |   /** Get an attribute value of an element. */
  219 |   async getAttribute(locator, attribute) {
  220 |     return this._resolve(locator).getAttribute(attribute);
  221 |   }
  222 | 
  223 |   /* ===== STATE CHECKS ===== */
  224 | 
  225 |   /**
  226 |    * Check if an element is visible (no throw).
  227 |    * @param {string|import('@playwright/test').Locator} locator
  228 |    * @returns {Promise<boolean>}
  229 |    */
  230 |   async isVisible(locator) {
  231 |     const element = this._resolve(locator);
  232 |     return element.isVisible();
  233 |   }
  234 | 
  235 |   /** Whether an element is enabled. */
  236 |   async isEnabled(locator) {
  237 |     return this._resolve(locator).isEnabled();
  238 |   }
  239 | 
  240 |   /** Whether an element is disabled. */
  241 |   async isDisabled(locator) {
  242 |     return this._resolve(locator).isDisabled();
  243 |   }
  244 | 
  245 |   /**
  246 |    * Count elements matching a locator.
  247 |    * @param {string|import('@playwright/test').Locator} locator
  248 |    * @returns {Promise<number>}
  249 |    */
  250 |   async count(locator) {
  251 |     return this._resolve(locator).count();
  252 |   }
  253 | 
  254 |   /* ===== DROPDOWNS (native <select>) ===== */
  255 | 
  256 |   /**
  257 |    * Select an option from a native dropdown by value.
  258 |    * @param {string|import('@playwright/test').Locator} locator
  259 |    * @param {string} value
  260 |    */
  261 |   async selectByValue(locator, value) {
  262 |     await this._resolve(locator).selectOption(value);
  263 |     logger.info(`Selected option "${value}" in: ${this._describe(locator)}`);
  264 |   }
  265 | 
  266 |   /** Select a dropdown option by its visible label. */
  267 |   async selectByLabel(locator, label) {
  268 |     await this._resolve(locator).selectOption({ label });
  269 |     logger.info(`Selected option "${label}" in: ${this._describe(locator)}`);
  270 |   }
  271 | 
  272 |   /** Select a dropdown option by index. */
  273 |   async selectByIndex(locator, index) {
  274 |     await this._resolve(locator).selectOption({ index });
  275 |     logger.info(
  276 |       `Selected option at index ${index} in: ${this._describe(locator)}`,
  277 |     );
  278 |   }
  279 | 
  280 |   /* ===== WAITS ===== */
  281 | 
  282 |   /**
  283 |    * Wait for an element to reach a given state.
  284 |    * @param {string|import('@playwright/test').Locator} locator
  285 |    * @param {'attached'|'detached'|'visible'|'hidden'} state
  286 |    */
```