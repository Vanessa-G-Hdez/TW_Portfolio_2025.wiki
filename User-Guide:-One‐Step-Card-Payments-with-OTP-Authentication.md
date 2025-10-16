# Guide: One-Step Card Payments with OTP Authentication

## Overview

**OTP (One-Time Password)** authentication adds an extra layer of security for online payments. It requires the user to enter a single-use password to confirm the ownership of a card before the transaction is completed.

This guide explains how to implement a **one-step card payment flow with OTP validation**, providing clear explanations, practical code examples, and integration tips — without referencing any specific provider.

---

## Purpose

Enable developers to integrate OTP verification into their payment flows to enhance security, validate card ownership, and minimize the risk of fraudulent transactions.

---

## Availability and Compatibility

The OTP feature can be implemented in various integration models:

- REST API (backend)
- JavaScript SDK (frontend)
- Hosted Fields integrations
- Custom web forms
- Payment button integrations

> **Note:** Compatibility with card types and brands may vary depending on the issuing bank and the integration method.

---

## How the OTP Process Works

1. The customer fills in their card details and clicks **“Pay”**.  
2. The system performs a **temporary random charge** (for example, between 1.01 and 9.99 in local currency).  
3. The charge amount serves as the **OTP value** that the customer must enter to validate ownership of the card.  
4. Once validated, the temporary charge is **automatically refunded**.  
5. The customer has a limited number of attempts (e.g., 3). Exceeding the limit will cause the transaction to fail or be flagged for review.

### Additional Notes
- The OTP expires after a certain time (e.g., 10 minutes).  
- If the OTP is incorrect, a specific error code will be returned.  

---

## Front-End Integration

### 1. Requesting the initial token

```json
{
  "token": "abcdef1234567890",
  "secureId": "123e4567-e89b-12d3-a456-426614174000",
  "secureService": "OTP"
}
```

This token links the payment session with the OTP verification process.

### 2. Validating the OTP

```js
requestSecureServiceValidation({
  secureServiceId: "123e4567-e89b-12d3-a456-426614174000",
  otpValue: "123"
}, (response) => {
  if (!response.code) {
    console.log("OTP validated successfully. Proceed with payment.");
  } else {
    console.error("Error:", response.error, "Code:", response.code, "Message:", response.message);
  }
});
```

---

## Hosted Fields Integration

If your integration uses hosted fields, define a `div` with the id `otp_id` to display the OTP input field within the payment form.

```html
<div id="otp_id"></div>
```

In your form configuration, handle the OTP validation events:

```js
cardInstance.onOTPValidation(
  () => {
    console.log("OTP is required to continue the payment.");
  },
  (error) => {
    console.error("OTP Error:", error.code, error.message);
  },
  () => {
    console.log("OTP successfully validated, proceeding with the transaction.");
  }
);
```

---

## Back-End Integration

Once the OTP is validated on the frontend, send the final payment request to your backend endpoint, including:

- The **session token** generated earlier  
- The **OTP confirmation**  
- The **payment details** (amount, currency, description, etc.)  

Example (simplified pseudo‑code):

```python
POST /api/payment
{
  "token": "abcdef1234567890",
  "otp_validated": true,
  "amount": 2500,
  "currency": "USD"
}
```

---

## Testing the Integration

In a sandbox or test environment, you can use sample cards and OTP values:

| Test Case         | Card Number         | Expected Result |
|-------------------|--------------------|-----------------|
| Successful Payment | 4111 1111 1111 1111 | OTP validated |
| Token Error        | 4000 0000 0000 0002 | Token error |
| OTP Error          | 4000 0000 0000 0003 | OTP validation failed |

Sample OTP for testing: `123`

---

## Best Practices

- Always display a clear message explaining why the OTP is required.  
- Validate the OTP format (digits only, specific length such as 3 digits).  
- Limit the number of retry attempts.  
- Avoid storing OTP values in plain text.  
- Log all OTP and payment validation events for auditing.  
- Test the full workflow before deploying to production.

---