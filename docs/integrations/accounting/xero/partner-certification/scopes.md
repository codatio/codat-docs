---
title: "Xero scopes by use case"
description: "Detailed guidance on the new granular access scopes required for the Xero partnership certification"
---

[Checkpoint 5: Scopes](https://developer.xero.com/documentation/xero-app-store/app-partner-guides/certification-checkpoints/#required-for-all-integrations), part of the Xero App Partner certification program, requires that apps have the minimal access to data as required by their use case.

To comply, you must define the access scopes you need for your intended use case. During the app review, Xero will ask you to justify your use of scopes and explain why you are accessing the related data.

We have mapped out the Xero scopes that apply to each specific Codat use case in the table below. You will also need these scopes regardless of the use case:

- `offline_access`
- `accounting.settings`

## About Xero's granular scopes

Xero is replacing its broad OAuth 2.0 scopes — most notably `accounting.transactions` — with a set of more granular scopes, so your app requests only the data it needs.

If you create a new Xero app on or after **March 2, 2026**, you must use the new granular scopes from day one. If your app already exists, you can begin requesting the granular scopes from **April 2026**, and you must complete your migration by **September 13, 2027**.

Granular scopes aren't applied to existing tokens automatically. Because your app is requesting a different set of permissions, each customer connection requires fresh, explicit consent, and you'll need customers to reauthenticate with the granular apps.

For full details, see Xero's [Granular Scopes FAQs](https://developer.xero.com/faq/granular-scopes) and the announcement post, [Upcoming changes to Xero accounting API scopes](https://devblog.xero.com/upcoming-changes-to-xero-accounting-api-scopes-705c5a9621a0).

## Scopes by Codat use case

| Xero Partnership Type                         | Codat Use Case                | Current (broad) Xero Scopes                                                                                                                                | New granular Xero scopes                                                                                                                                                                                                                                                      |
| --------------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial Services - Bank Feeds               | Reconciling bank transactions | `bankfeeds`                                                                                                                                                | `bankfeeds`                                                                                                                                                                                                                                                                   |
| Financial Services - Lending                  | Lending - Loan qualification  | `accounting.reports.read`<br/>`accounting.transactions`<br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`accounting.reports.bankstatement.read` | `accounting.invoices`<br/>`accounting.payments` <br/>`accounting.banktransactions` <br/>`accounting.reports.balancesheets.read` <br/>`accounting.reports.profitandloss.read`<br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`accounting.reports.banksummary.read` |
| Financial Services - Lending                  | Lending - Invoice finance     | `accounting.reports.read`<br/>`accounting.transactions`<br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`accounting.reports.bankstatement.read` | `accounting.invoices` <br/>`accounting.payments`<br/>`accounting.banktransactions` <br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`accounting.reports.balancesheets.read`                                                                                        |
| App Store and Financial Services - Bank Feeds | Managing expenses             | `accounting.transactions`<br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`bankfeeds`                                                           | `accounting.banktransactions`<br/>`accounting.contacts`<br/>`accounting.attachments`<br/>`bankfeeds`                                                                                                                                                                          |
| App Store                                     | Dashboarding                  | Read-only configuration required. Please work with your implementation specialist to configure scopes.                                                     | Read-only configuration required. Please work with your implementation specialist to configure scopes.                                                                                                                                                                        |
| App Store                                     | Automating payables           | `accounting.transactions`<br/>`accounting.contacts`<br/>`accounting.attachments`                                                                           | `accounting.invoices`<br/>`accounting.payments`<br/>`accounting.banktransactions`<br/>`accounting.contacts`<br/>`accounting.attachments`                                                                                                                                      |
| App Store                                     | Automating receivables        | `accounting.transactions`<br/>`accounting.contacts`<br/>`accounting.attachments`                                                                           | `accounting.invoices`<br/>`accounting.payments`<br/>`accounting.contacts`<br/>`accounting.attachments`                                                                                                                                                                        |
| App Store                                     | Integrating commerce data     | `accounting.journals.read`<br/>`accounting.transactions`<br/>`accounting.contacts`                                                                         | `accounting.invoices`<br/>`accounting.payments`<br/>`accounting.banktransactions`<br/>`accounting.journals.read` _(needs Advanced tier)_<br/>`accounting.contacts`                                                                                                            |
| App Store                                     | Managing payroll              | `accounting.journals.read`<br/>`accounting.transactions`                                                                                                   | `accounting.manualjournals`<br/>`accounting.journals.read` _(needs Advanced tier)_                                                                                                                                                                                            |
| App Store and Financial Services              | Spend Insights                | `accounting.contacts`<br/>`accounting.attachments`<br/>`accounting.transactions`                                                                           | `accounting.invoices`<br/>`accounting.payments` <br/>`accounting.banktransactions` <br/>`accounting.contacts`<br/>`accounting.attachments`                                                                                                                                    |
| App Store and Financial Services              | FX Insights                   |                                                                                                                                                            | `accounting.invoices`<br/>`accounting.payments` <br/>`accounting.banktransactions` <br/>`accounting.contacts`<br/>`accounting.attachments`                                                                                                                                    |

### A note on the Xero Advanced tier

The `accounting.journals.read` scope is only available to apps on Xero's **Advanced** tier. The Advanced tier requires app certification, a security assessment, and Xero's approval of your use case for the Journals endpoint. If your use case requires it, confirm your Xero subscription level before submitting for certification.

Financial Services partners with a Financial Services contract in place with Xero can access the Journals endpoint without moving to the Advanced tier.

This requirement doesn't apply to manual journals (`accounting.manualjournals`). For details of how this change affects the Journal entries, Cash flow statement, and Bank transactions data types for Xero connections, see our [update on Xero granular scopes](/updates/261210-xero-granular-scopes-deprecation).
