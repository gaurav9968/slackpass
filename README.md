<div align="center">

<img src="screenshots/banner.jpg" alt="SlackPass: sign-in and checkout for Indian commerce" width="100%">

# SlackPass

**A shared sign-in and checkout layer for Indian online stores**

[![Website](https://img.shields.io/badge/website-live-0E9F6E)](https://slackpass.slackroid.com)
[![Status](https://img.shields.io/badge/status-invite--only%20beta-5B8CFF)](https://slackpass.slackroid.com)
[![Web SDK](https://img.shields.io/badge/web%20SDK-JavaScript-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Flutter](https://img.shields.io/badge/package-Flutter-02569B?logo=flutter&logoColor=white)](#tech-stack)
[![Backend](https://img.shields.io/badge/API-PHP%208%20%2B%20MySQL-777BB4?logo=php&logoColor=white)](#tech-stack)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Website](https://slackpass.slackroid.com) · [Live on Slackroid Marketplace](https://marketplace.slackroid.com) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** SlackPass is a commercial product and its source code is proprietary.
> This is a portfolio showcase with a product overview, architecture notes and screenshots.
> **It contains no source code and is not open source.**

---

## The problem

Online shoppers often create a new account and type the same address at every store. For the store, that adds steps before payment. Cash on delivery (COD) orders can also be returned to the store undelivered (RTO), which adds cost.

## The solution

SlackPass gives shoppers one account, based on their mobile number, across participating stores. Each store keeps its own brand, customers, products and payments.

It is in an invite-only beta. [Slackroid Marketplace](https://marketplace.slackroid.com) uses it for sign-in.

## Features

### For stores

| Area | Features |
|---|---|
| Sign-in | WhatsApp or SMS codes, password, Google and Truecaller. Each store chooses its methods |
| Addresses | Saved addresses shared with the shopper's consent, with address-quality hints |
| Checkout | A ready-made hosted checkout, or support for a store's existing checkout |
| Payments | Online payments through the store's own Razorpay account |
| COD | A delivery-risk check that helps decide when to offer COD |
| Dashboard | Orders, sign-in reports, abandoned checkouts, offers, branding, keys and integration settings |

### For shoppers

- **Continue as you:** a shopper signed in at one store can be offered quick sign-in at another.
- **Separate passwords:** each store can have its own password for the same mobile number.
- **Consent:** addresses are shared between stores only if the shopper agrees.
- **One place for details:** orders, addresses and GST profiles are kept in the SlackPass account.

Available features depend on the store's setup and the shopper's device.

## Screenshots

### Sign-in on a store

<table>
<tr>
<td><img src="screenshots/sign-in.jpg" alt="SlackPass sign-in on desktop" width="560"></td>
<td><img src="screenshots/mobile-sign-in.jpg" alt="SlackPass sign-in on a phone" width="200"></td>
</tr>
</table>

### SlackPass website

<table>
<tr>
<td><img src="screenshots/home.jpg" alt="SlackPass home page" width="420"></td>
<td><img src="screenshots/for-stores.jpg" alt="Features for stores" width="420"></td>
</tr>
<tr>
<td><img src="screenshots/for-shoppers.jpg" alt="Features for shoppers" width="420"></td>
<td align="center"><img src="screenshots/mobile-home.jpg" alt="SlackPass website on a phone" width="180"></td>
</tr>
</table>

People, order counts and account details in the SlackPass website screenshots, and the store "Kavya Crafts", are examples and not real customer data.

## Architecture

```mermaid
flowchart LR
  W[Store website] --> SDK[Web SDK]
  F[Store app] --> FP[Flutter package]
  SV[Store server] --> API
  SDK --> API[SlackPass API<br/>PHP 8]
  FP --> API
  D[Merchant dashboard] --> CORE
  API --> CORE[Identity, consent,<br/>checkout and risk]
  CORE --> DB[(MySQL)]
  CORE --> AUTH[OTP, Google<br/>and Truecaller]
  CORE <--> RZ[Store's own<br/>Razorpay account]
  CORE -->|signed webhooks| SV
```

Read more in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **Private cross-store sign-in.** "Continue as" appears inside a SlackPass frame, so the store's page does not learn who the shopper is until they tap. The tap creates a short-lived, one-time code for that store.
- **Works when frame cookies are blocked.** If a browser blocks cookies in frames, sign-in can continue in a SlackPass window.
- **Passwords stay separate.** Passwords are stored as hashes for each store, so one store's password does not work at another.
- **Prices come from the server.** Hosted checkout uses the cart sent by the store's server and does not trust prices from the browser.
- **Reliable webhooks.** Order updates sent to stores are signed, and failed deliveries are retried with increasing delays.
- **Two ways to check out.** Stores can use the hosted checkout, or keep their own pricing and order system.
- **Built for web and mobile.** Sign-in is a centred popup on large screens and a bottom sheet on phones.

## Tech stack

| Layer | Technologies |
|---|---|
| Web SDK | Vanilla JavaScript |
| Mobile | Flutter package, Dart |
| Backend | PHP 8, MySQL, REST API |
| Dashboard and website | PHP, JavaScript, CSS |
| Payments | Razorpay |
| Sign-in | WhatsApp and SMS codes, passwords, Google Sign-In, Truecaller |

## About

Built by **Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

[Portfolio](https://gauravbansal.slackroid.com/) · [GitHub](https://github.com/gaurav9968)

Related projects: [Updeshad](https://github.com/gaurav9968/updeshad) · [Slackroid Web](https://github.com/gaurav9968/slackroid-web) · [Slackroid Tools](https://github.com/gaurav9968/slackroid-tools) · [NumStock](https://github.com/gaurav9968/numstock) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace) · [Slackway](https://github.com/gaurav9968/slackway)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** Published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).

Third-party names and logos belong to their owners.
