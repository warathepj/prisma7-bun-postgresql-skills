---
name: add-new-pair
description: Guide for adding or changing currency pairs in the exchange rate tracker app.
---

# Add New Currency Pair

This skill outlines the process for modifying the frontend application to track different or additional currency pairs.

## When to use this skill

- When the user wants to switch the tracked currency (e.g., from USD/GBP to EUR/USD).
- When the user wants to add support for multiple currencies.

## How to use it

### 1. Identify the API Endpoint
The application uses the `hexarate` API. The basic structure is:
`https://hexarate.paikama.co/api/rates/<FROM_CURRENCY>/<TO_CURRENCY>/latest`

Example: `https://hexarate.paikama.co/api/rates/EUR/USD/latest`

### 2. Modify `frontend/index.html`

Locate the `apiUrl` constant in the script section:

```javascript
const apiUrl = 'https://hexarate.paikama.co/api/rates/USD/GBP/latest';
```

#### To change the default pair:
Replace `USD` and `GBP` with the desired currency codes.

#### To add multiple pairs:
1. Create an array of pairs.
2. Iterate through them and fetch data for each.
3. Update the DOM to append multiple rate cards instead of a single result.

### 3. Verify
Run the application and check that the new rates are displayed correctly.
