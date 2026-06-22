# SauceDemo Playwright Automation

**Name:** Shahmeer Azhar Kaleem
**Student ID:** SE231090

## Project Structure

```
.
├── tests/
│   ├── partA.spec.js   # Part A - Automation basics (6 tests)
│   └── login.spec.js   # Part B - Login tests using Page Object Model
├── pages/
│   └── LoginPage.js    # LoginPage class (goto, login methods)
├── playwright.config.js
├── package.json
└── README.md
```

## How to Run the Tests

1. Install dependencies:
   ```
   npm install
   npx playwright install
   ```
2. Run all tests:
   ```
   npx playwright test
   ```
3. View the HTML report:
   ```
   npx playwright show-report
   ```

## Test Coverage

**Part A — tests/partA.spec.js**
- Login with valid credentials → lands on inventory page
- Login with invalid password → error message visible
- Add 2 items to cart → cart badge shows "2"
- Complete checkout flow → "Thank you for your order!" visible
- Logout → redirected back to login page
- Sort products by price (low to high) → first price ≤ last price

**Part B — tests/login.spec.js + pages/LoginPage.js**
- Uses a `LoginPage` class with `goto()` and `login(username, password)` methods
- Positive login test (valid credentials)
- Negative login test (invalid password)
