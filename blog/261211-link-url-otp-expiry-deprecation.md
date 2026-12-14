---
title: "Upcoming 2027-04-02: One-time passwords and expiry required on Link URLs"
date: "2026-12-11"
tags: ["Deprecation", "Link"]
description: "Codat will require a one-time password on every Link URL. Link URLs without one will stop working."
authors: avanjani
---

Codat is making one-time passwords (OTPs) mandatory on every Link URL. A Link URL that does not carry an OTP will stop working on **2 April 2027**, or at the end of any longer notice period set out in your contract with Codat, whichever is later.

<!--truncate-->

## What's changing

Today, a Link URL can be issued in two ways:

- **With a one-time password:** the URL carries an OTP that is exchanged for a session when the business opens it. The URL can only be used once and expires after a set period.
- **Without a one-time password:** the URL doesn't carry a unique OTP, so it can be reused and never expires.

Link URLs without an OTP are deprecated and will be removed. A URL without an OTP works for anyone who holds it for as long as the company exists. From the removal date, every Link URL Codat issues will carry an OTP and expire.

This also applies to the generic invite links created by the Invite Company flow in the Portal, which can't carry an OTP. See the [Invite Company deprecation notice](/updates/261201-invite-company-deprecation) for details.

## Alternatives

Turn on **Link expiry** in the Portal. Once it's on, the Link URLs Codat issues carry an OTP and expire. Use the Link URL that Codat issues for each company, either from the company in the [Codat Portal](https://app.codat.io/companies) or from the API:

- The `redirect` property returned by the [Create company](/platform-api#/operations/create-company) and [Get company](/platform-api#/operations/get-company) endpoints.
- The `linkUrl` property of a connection returned by the [Get connection](/platform-api#/operations/get-connection) endpoint.

Both carry an OTP as a query parameter and expire. Request the URL just before you share it, and don't store it for later use.

## Action required

From 2 April 2027, every Link URL will carry an expiry. You can choose how long Link URLs stay valid in the **Link expiry** setting in the Portal, under **Settings > Auth flow > Link > Onboarding**. You can set it from 1 to 14 days, and the default is 7 days.

The setting is available in the Portal now. As soon as you turn it on, Link URLs you create expire after the period you choose, so you can switch it on and test it before the removal date.

If you already use Link URLs with an OTP, check the **Link expiry** setting to see how long they last.

![The Link expiry setting on the Onboarding tab of the Link settings page in the Codat Portal, with a dropdown to choose how many days each Link URL stays valid](/img/updates/261211-portal-link-expiry-setting.png)

To prepare for the change:

- Choose a Link expiry that gives your customers enough time to connect.
- Tell your customers how long their Link URL is valid each time you share one, so they connect before it expires.
- If a Link URL expires before a business connects, share a new one from the Portal.
- If you get Link URLs from the API, request a new one each time you share it instead of storing it.
- If your code adds query parameters to Link URLs, for example `link.showSandboxIntegrations=false`, make sure it handles URLs that already contain a query string.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

From 2 April 2027, or the later date that applies under your contract, a business that opens a Link URL without an OTP tied to it will not be able to connect.

Existing companies and their connections are unaffected and continue to sync.
