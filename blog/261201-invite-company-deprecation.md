---
title: "Upcoming 2027-04-02: Deprecation & removal of the Invite Company flow in Codat Portal"
date: "2026-12-01"
tags: ["Deprecation", "Portal", "Link"]
description: "Codat is retiring the Invite Company flow and its generic invite links in favour of unique, expiring links created through the Create Company flow."
authors: avanjani
---

Codat is deprecating the **Invite Company** flow in Codat Portal, and the generic invite links it generates, in favour of unique, expiring links created through the **Create Company** flow. The Invite Company option will be removed from Codat Portal on **2 April 2027**, and all links created from it will stop working on that date or at the end of any longer notice period set out in your contract with Codat, whichever is later. Your Codat account manager will confirm the date that applies to you.

<!--truncate-->

## What's changing

Codat Portal has supported two ways to invite a business to connect through Link sharing:

- **Create Company**: you create the company in Portal first, then share the unique link that belongs to it. This is the standard method.
- **Invite Company**: Portal generates one generic link that can be shared with any number of businesses. The company is created when the business opens the link and enters its details.

The Invite Company flow is deprecated and will be removed. A generic invite link is a single URL that works for anyone who holds it, for as long as it exists. It cannot expire, it cannot be tied to a specific business, and once it has been shared there is no way to identify who is using it or to revoke it. These properties cannot be made secure, so we are standardising on unique links for all new connections.

Custom generic links configured for individual clients are included in this deprecation. They will stop working on 2 April 2027, or at the end of any longer notice period set out in your contract with Codat, whichever is later. Your Codat account manager will confirm the date that applies to you.

## Alternatives

For manual Link sharing, use the Create Company flow for all new connections. You can create a company in Portal or programmatically with the [Create company](/platform-api#/operations/create-company) endpoint. Each company receives its own link. Compared with a generic invite link, a unique link:

- Is only meant for the business it was created for.
- Expires after a set period, so a leaked or forwarded link cannot be used indefinitely.

Alongside this change, we are adding configurability to support clients moving from Invite Company:

- **Configurable link expiry**: set how long unique links stay valid for your organisation. The default is 7 days and the maximum is 14 days. If a link expires, the business can request a new one from you. See [Link URL expiry](/auth-flow/authorize-hosted-link#link-url-expiry).

## Action required

If you don't use the Invite Company flow or a custom generic invite link, **no action is required**.

If you currently use Invite Company or a custom generic invite link:

- Switch to the Create Company flow for all new invitations. We recommend doing this as soon as possible rather than waiting for the removal date, so your teams can get used to the new flow while the existing one remains available.
- Find every place the generic link is used, such as email templates, scripts and web pages, and replace it with the new process.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

On 2 April 2027, the Invite Company option will no longer appear in Codat Portal, and any generic invite link, including custom links configured for your organisation, will stop working on that date, or at the end of any longer notice period set out in your contract with Codat, whichever is later. A business that opens one of these generic links after that date will not be able to connect.

Existing companies and their connections are unaffected and continue to sync. Any client still inviting businesses through a generic link must move to Create Company to continue connecting new businesses.
