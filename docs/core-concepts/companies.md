---
title: "Companies"
description: "Your customer within Codat"
tags:
  - Core concept
---

In Codat, a company represents a business sharing access to their data. Each company can have multiple [data connections](/core-concepts/connections) to different data sources such as one connection to [Xero](/integrations/accounting/xero/accounting-xero) for accounting data, two connections to [Plaid](/integrations/banking/plaid/banking-plaid) for two bank accounts and a connection to [Zettle](/integrations/commerce/zettle/commerce-zettle) for POS data.

Typically each company is one of your customers.

When you create a company, you can specify a `name` and we will automatically generate a unique `id` for the company. You can also add a `description` to store any additional information about the company.

Each company has a `redirect` URL that sends the business to [Hosted Link](/auth-flow/authorize-hosted-link) to connect their data sources. If the URL expires, the company's `redirectExpiryUtc` gives the UTC time it stops working. The field is absent when the URL doesn't expire. To learn more, see [Link URL expiry](/auth-flow/authorize-hosted-link#link-url-expiry).

## If you're just getting started...

You can use the Codat portal to create and manage companies,

- [Add a new company](/configure/portal/companies#add-a-new-company)
- [Manage companies via the Portal](/configure/portal/companies)

## If you're scaling...

You probably want to use our API. Each of our API references (and associated SDKs) includes the necessary endpoints for creating and updating companies.

If you're just looking to leverage our company management functionality, you can also use our [Platform API](/platform-api#).

- [Create a new company](/platform-api#/operations/create-company) - `POST /companies`
- [List your existing companies](/platform-api#/operations/list-companies) - `GET /companies`
- [Update an existing company](/platform-api#/operations/update-company) - `PUT /companies/{companyId}`

:::caution Forbidden characters in company names

Company names may only contain letters, numbers, spaces, and the following symbols: `-`, `'`, `&`, `@`, `.`, `,`, `?`, `!`.

Any forbidden characters will be removed from your company name. For example: `Example Company (Codat[1])` will be created as `Example Company Codat1`.
:::

---

## Read next

- Next concept: [Connections](/core-concepts/connections)
- `POST /companies` - [API ref](/platform-api#/operations/create-company)
- `GET /companies` - [API ref](/platform-api#/operations/list-companies)
- `PUT /companies/{companyId}` - [API ref](/platform-api#/operations/update-company)
- [Platform API](/platform-api#)
