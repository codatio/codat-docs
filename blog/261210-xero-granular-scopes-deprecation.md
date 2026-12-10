---
title: "Upcoming 2027-09-13: Xero granular scopes and changes to Journals and Bank Transactions"
date: "2026-12-10"
tags: ["Deprecation", "Xero"]
description: "Xero is retiring its broad API scopes on 13 September 2027. Journals will need an Advanced tier app or a Financial Services contract, and Bank Transactions will no longer be available for Xero connections."
authors: habbajobir
---

Xero is replacing its broad OAuth 2.0 scopes with a set of [granular scopes](/integrations/accounting/xero/partner-certification/scopes#about-xeros-granular-scopes). The old scopes stop working on **13 September 2027**. Most clients don't need to do anything beyond relinking their Xero connections, but clients that read **Journals** or **Bank Transactions** from Xero are affected.

<!--truncate-->

## What's changing

Xero is moving all apps from broad scopes, such as `accounting.transactions`, to granular scopes that only grant access to the data an app needs. Alongside this change, Xero is updating its [developer pricing and access policy](https://developer.xero.com/pricing). Two Codat data types are affected for Xero connections.

### Journals

Reading journals from Xero requires the `accounting.journals.read` scope. Under Xero's new model, this scope is only available to:

- **Ecosystem (App Store) partners** on Xero's **Advanced** tier. The Advanced tier requires app certification, a security assessment, and Xero's approval of your use case for the Journals endpoint.
- **Financial Services partners** with a Financial Services contract in place with Xero.

If your Xero app was created on or after 2 March 2026, linking a company with the Journals scope enabled will fail unless your app meets these requirements. We'll only enable the Journals scope for clients who confirm they meet them.

This change doesn't affect manual journals.

### Bank Transactions

Codat builds the Bank Transactions data type for Xero from Xero's bank statement report. Xero is deprecating this report, and there's no equivalent data available under the granular scopes.

As a result, Bank Transactions (`GET /companies/{companyId}/connections/{connectionId}/data/bankAccounts/{accountId}/bankTransactions`) will no longer be available for Xero connections. Codat doesn't offer an alternative source for this data.

The following are **not** affected:

- Pushing bank transactions to Xero, for example in expense management and bank feeds use cases.
- Banking API transactions (`/data/banking-transactions`), which come from bank connections, not Xero.

## Action required

If you don't read Journals or Bank Transactions from Xero, **no action is required** beyond making sure your customers relink their Xero connections before 13 September 2027, as described below.

If you read **Journals** from Xero, do one of the following before 13 September 2027:

- Confirm your Xero app is on the Advanced tier and certified, and that Xero has approved your use of the Journals endpoint.
- Confirm you have a Financial Services contract in place with Xero.

Once you've confirmed either of these, let your Codat account manager or our [support team](mailto:support@codat.io) know so we can keep the Journals scope enabled. If you don't meet these requirements, contact Xero directly.

If you read **Bank Transactions** from Xero, review where you use this data and plan to stop relying on it before 13 September 2027.

Codat sets scopes when a company links. Existing connections keep their current scopes until they're reauthorized, so your customers need to relink their Xero connections with the new granular scopes before 13 September 2027.

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

On 13 September 2027, Xero will stop accepting the old broad scopes. Xero connections that haven't been relinked with granular scopes will stop syncing.

If you read Journals and don't meet Xero's requirements, Journals will no longer sync for your Xero connections. Bank Transactions will no longer be available for any Xero connection.
