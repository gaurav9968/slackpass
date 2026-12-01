# Architecture

A high-level overview of SlackPass. Source code, security settings, infrastructure details and pricing are private.

## Components

| Component | Role |
|---|---|
| Web SDK | Adds the sign-in and checkout sheet to a store's website |
| Flutter package | Adds SlackPass to a store's Flutter app |
| API | Handles identity, consent, addresses, orders and checkout |
| Cross-store sign-in | Lets a returning shopper choose "Continue as" at another participating store |
| Merchant dashboard | Lets each store manage its settings, keys, offers and reports |

## Cross-store sign-in

```mermaid
sequenceDiagram
  participant U as Shopper
  participant S as Store page
  participant F as SlackPass frame
  participant A as SlackPass API
  U->>S: Opens sign-in
  S->>F: Loads the SlackPass frame
  F-->>U: Shows "Continue as you"
  Note over S,F: The store page cannot see the shopper's identity yet
  U->>F: Taps Continue
  F->>A: Requests a one-time code for this store
  A-->>F: Returns a short-lived code
  F-->>S: Passes the code
  S->>A: Exchanges the code
  A-->>S: Signs the shopper in to this store
```

If the browser blocks cookies in frames, a SlackPass window can be used instead.

## Hosted checkout

```mermaid
sequenceDiagram
  participant M as Store server
  participant K as SlackPass sheet
  participant A as SlackPass API
  participant R as Store's Razorpay account
  M->>A: Creates a checkout with cart and prices
  A-->>M: Returns checkout details
  M-->>K: Opens checkout for the shopper
  K->>A: Sends the address and payment choice
  A->>R: Creates a payment order
  K->>R: Shopper pays
  R-->>K: Returns a signed payment result
  K->>A: Confirms the payment
  A->>A: Verifies the signature
  A-->>M: Sends a signed webhook
```

This diagram shows an online payment. Stores with their own checkout can keep it. SlackPass then handles the shopper's identity, addresses and payment interface, while the store sets prices and creates the order.

## Design decisions

**A mobile number identifies the shopper.** Other methods, such as Google, are linked to a mobile number. This lets one shopper use different sign-in methods.

**Each store has its own access.** Shopper access tokens and passwords are separate for each store.

**Browser and server access are different.** Browser keys work with a list of allowed website origins. Private keys are only for a store's server.

**Stores keep control of payments.** Payments go through each store's own Razorpay account, not a shared SlackPass account.

**COD depends on risk.** Checkout can use a delivery-risk check when deciding which payment options to offer.

## Privacy and security

- Saved addresses are shared between stores only with the shopper's consent.
- Passwords are hashed, and saved integration credentials are encrypted.
- Secret API keys are stored as hashes.
- Sign-in requests are rate limited.
- The cross-store sign-in cookie cannot be read by page scripts.
- Payment signatures are checked before an online payment is confirmed.

---

© 2026 Gaurav Bansal / Slackroid. All rights reserved. See [LICENSE](LICENSE).
