---
title: "Upcoming 2027-04-02: accessToken required in the Link SDK"
date: "2026-12-10"
tags: ["Deprecation", "Link"]
description: "The accessToken property of the Link SDK will become required. The SDK will not load the connection flow without one."
authors: avanjani
---

Codat is making the `accessToken` property mandatory in the Link SDK. The SDK will stop loading the connection flow when it is initialized without an access token on **2 April 2027**, or at the end of any longer notice period set out in your contract with Codat, whichever is later. Your Codat account manager will confirm the date that applies to you.

<!--truncate-->

This notice covers the embedded Link SDK.

## What's changing

By default, the Link SDK already requires an access token to verify your customer. Some clients have asked their Codat account manager to switch this requirement off, so their SDK loads without one. Initializing the SDK without an access token is deprecated and that option will be removed. From the removal date, the `accessToken` property will be required for all clients, and the SDK will not load the connection flow without one.

## Action required

If you already pass an access token every time you initialize the Link SDK, **no action is required**.

If you initialize the Link SDK without an access token:

- Register the domains your application requests tokens from using the [Set CORS settings](/platform-api#/operations/set-cors-settings) endpoint. Access tokens don't work until these origins are registered.
- Request an access token for the company from the [Get company access token](/platform-api#/operations/get-company-access-token) endpoint on your server.
- Set it as the `accessToken` property when you initialize the SDK. See [Authorize user](/auth-flow/authorize-embedded-link#authorize-user) for details.
- Request a new token for each session instead of storing it. Access tokens expire after one day.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

From 2 April 2027, or the later date that applies under your contract, the Link SDK will not load the connection flow if it is initialized without an access token, so businesses will not be able to connect through your embedded flow.

Existing companies and their connections are unaffected and continue to sync.
