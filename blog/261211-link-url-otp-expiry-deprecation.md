---
title: "Upcoming 2027-04-02: One-time passwords and expiry required on Link URLs"
date: "2026-12-11"
tags: ["Deprecation", "Link"]
description: "Codat will require a one-time password on every Link URL. Link URLs without one will stop working."
authors: avanjani
---

Codat is making one-time passwords (OTPs) mandatory on every Link URL. A Link URL that does not carry an OTP will stop working on **2 April 2027**, or at the end of any longer notice period set out in your contract with Codat, whichever is later. Your Codat account manager will confirm the date that applies to you.

<!--truncate-->

This notice covers hosted Link URLs. If you embed the Link SDK, see the separate notice on `accessToken` becoming required in the Link SDK.

## What's changing

Today, a Link URL can be issued in two ways:

- **With a one-time password:** the URL carries an OTP that is exchanged for a session when the business opens it. The URL expires after a set period.
- **Without a one-time password:** the URL doesn't carry a unique OTP and doesn't expire.

Link URLs without an OTP are deprecated and will be removed. A URL without an OTP works for anyone who holds it for as long as the company exists, so it cannot be made secure. From the removal date, every Link URL Codat issues will carry an OTP and expire.

## Alternatives

Use the Link URL with an OTP that Codat issues for each company. You can copy it from the company in the [Codat Portal](https://app.codat.io/companies), or read it from the `redirect` property returned by the [Create company](/platform-api#/operations/create-company) and [Get company](/platform-api#/operations/get-company) endpoints.

Request the URL when you are ready to share it, because it expires. The default expiry is 7 days, and you will be able to set it to up to 14 days in the **Link expiry** setting in the Portal.

![The Link expiry setting in the Codat Portal, with a dropdown to choose how many days each Link URL stays valid](/img/updates/261211-portal-link-expiry-setting.png)

## Action required

If you already share the Link URL shown in the Portal or returned by the API, without storing or rebuilding it, **no action is required**.

If you build Link URLs yourself or store them for later use:

- Stop building Link URLs from the company ID. Always use the URL Codat issues.
- Do not store a Link URL for reuse. Request a new one each time you invite a business.
- Find every place a stored or hand-built Link URL is used, such as email templates, scripts and web pages, and replace it with the new process.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

From 2 April 2027, or the later date that applies under your contract, a business that opens a Link URL without an OTP will not be able to connect.

Existing companies and their connections are unaffected and continue to sync.
