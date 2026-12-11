---
title: "Upcoming 2027-09-13: Xero granular scopes and changes to Journal entries, Cash flow statement, and Bank transactions"
date: "2026-12-10"
tags: ["Deprecation", "Xero"]
description: "Xero is retiring its broad API scopes on 13 September 2027. Codat is moving all clients to granular scopes ahead of that date, which affects the Journal entries, Cash flow statement, and Bank transactions data types for Xero connections."
authors: habbajobir
---

Xero is replacing its broad OAuth 2.0 scopes with a set of [granular scopes](/integrations/accounting/xero/partner-certification/scopes#about-xeros-granular-scopes), and the old scopes stop working on **13 September 2027**. We're moving all clients to granular scopes ahead of that date. When your client is moved, three Codat data types are affected for Xero connections: **Journal entries**, **Cash flow statement**, and **Bank transactions**.

<!--truncate-->

## What's changing

Xero is moving all apps from broad scopes, such as `accounting.transactions`, to granular scopes that only grant access to the data an app needs. Alongside this change, Xero is updating its [developer pricing and access policy](https://developer.xero.com/pricing).

We're moving all clients to granular scopes ahead of Xero's 13 September 2027 cut-off. The changes below apply to your Xero connections as soon as your client is moved, not on Xero's cut-off date.

### Journal entries and Cash flow statement

Codat builds two data types for Xero from Xero's Journals endpoint:

- Journal entries (`journalEntries`)
- Cash flow statement (`cashFlowStatement`)

Reading Xero's Journals endpoint requires the `accounting.journals.read` scope. Under Xero's new model, this scope is only available to:

- **Ecosystem (App Store) partners** on Xero's **Advanced** tier. The Advanced tier requires app certification, a security assessment, and Xero's approval of your use case for the Journals endpoint.
- **Financial Services partners** with a Financial Services contract in place with Xero.

When your client is moved, `journalEntries` and `cashFlowStatement` stop being available for your Xero connections, unless you've confirmed to us that you meet these requirements. If your Xero app was created on or after 2 March 2026, linking a company with the Journals scope enabled will fail unless your app meets them.

This change doesn't affect manual journals.

### Bank transactions

Codat builds the Bank transactions data type (`bankTransactions`) for Xero from Xero's bank statement report. Xero is deprecating this report, and there's no equivalent data available under the granular scopes.

When your client is moved, Bank transactions (`GET /companies/{companyId}/connections/{connectionId}/data/bankAccounts/{accountId}/bankTransactions`) stops being available for your Xero connections. Codat doesn't offer an alternative source for this data.

The following are **not** affected:

- Pushing bank transactions to Xero, for example in expense management and bank feeds use cases.
- Banking API transactions (`/data/banking-transactions`), which come from bank connections, not Xero.

## Action required

If you don't read `journalEntries`, `cashFlowStatement`, or `bankTransactions` from Xero, **no action is required** until we let you know your client has been moved.

If you read `journalEntries` or `cashFlowStatement` from Xero, contact your Codat account manager or our [support team](mailto:support@codat.io) to confirm one of the following:

- Your Xero app is on the Advanced tier and certified, and Xero has approved your use of the Journals endpoint.
- You have a Financial Services contract in place with Xero.

We'll keep these data types available for your Xero connections once you've confirmed. If you don't meet these requirements, contact Xero directly.

If you read `bankTransactions` from Xero, stop relying on this data before your client is moved.

### Relinking Xero connections

Codat sets scopes when a company links, based on whether your client has been moved to granular scopes. Relinking before your client is moved requests the old broad scopes, so your customers would need to relink again.

Once we've moved your client, we'll let you know when to ask your customers to relink their Xero connections. They must relink before 13 September 2027.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

When your client is moved to granular scopes, `bankTransactions` stops being available for your Xero connections. `journalEntries` and `cashFlowStatement` also stop being available, unless you've confirmed you meet Xero's requirements for the Journals endpoint.

On 13 September 2027, Xero will stop accepting the old broad scopes. Xero connections that haven't been relinked with granular scopes by then will stop syncing.
