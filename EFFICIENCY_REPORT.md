# Efficiency Report for buy-me-a-burretho

This report identifies several areas in the codebase where efficiency could be improved.

## 1. Style Insertion is Not Idempotent (Fixed in this PR)

The `addStyles()` function creates a new `<style>` element and inserts CSS rules every time it's called. If `addButtonToDOM()` is ever called multiple times, this results in duplicate style elements in the DOM, causing the browser to parse and manage the same CSS rules repeatedly, triggering unnecessary style recalculations.

Additionally, the function uses six separate `insertRule()` calls instead of setting the CSS as a single string. Each `insertRule()` call requires parsing the rule and potentially updating style information.

**Before:**
```javascript
let addStyles = () => {
  let style = document.createElement('style');
  document.head.appendChild(style);
  style.sheet.insertRule(`@font-face { ... }`)
  style.sheet.insertRule(`#buy-me-a-burretho { ... }`)
  // ... 4 more insertRule calls
}
```

**After:**
```javascript
let addStyles = () => {
  if (document.getElementById('buy-me-a-burretho-style')) return;
  
  const style = document.createElement('style');
  style.id = 'buy-me-a-burretho-style';
  style.textContent = `
    @font-face { ... }
    #buy-me-a-burretho { ... }
    /* all rules in one string */
  `;
  document.head.appendChild(style);
};
```

## 2. Button Creation is Not Idempotent

The `addButtonToDOM()` function creates and inserts a new button element every time it's called without checking if one already exists. If called multiple times, this would create duplicate buttons in the DOM.

**Recommendation:** Add a guard to check if the button already exists before creating a new one:
```javascript
let addButtonToDOM = () => {
  const existing = document.getElementById('buy-me-a-burretho');
  if (existing) return existing;
  // ... rest of function
};
```

## 3. Potential Repeated Network Calls in usdToWei

The `usdToWei()` function fetches the ETH price from CoinMarketCap on every call. If this function were called on every user click (as the commented-out code suggests was the plan), each click would trigger a fresh HTTP request. This is slow for the user and unnecessary if prices can be reused for a short period.

**Recommendation:** Cache the ETH price in memory with a short TTL (e.g., a few minutes), or prefetch the price at initialization to reduce perceived latency on the first click.

## 4. webThreeEnabled Can Throw an Error

The `webThreeEnabled()` function uses `if (web3)` which will throw a `ReferenceError` if `web3` is not defined in the global scope. Throwing an error is significantly more expensive than a simple property check and prevents the rest of the code from running.

**Before:**
```javascript
let webThreeEnabled = () => {
  if (web3) { return true }
  return false
}
```

**Recommendation:**
```javascript
let webThreeEnabled = () => typeof web3 !== 'undefined';
```

## 5. Incorrect Exponent Operator (Bug)

In the `usdToWei()` function, the line `let wei = eth * 10^18` uses the bitwise XOR operator (`^`) instead of the exponentiation operator (`**`). This results in `10 ^ 18 = 24` instead of `10 ** 18 = 1000000000000000000`, producing completely incorrect wei amounts.

**Recommendation:**
```javascript
let wei = eth * 10 ** 18;
```

Or use `1e18` for clarity:
```javascript
let wei = eth * 1e18;
```
