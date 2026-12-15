---
title: "Upcoming 2027-04-02: Link URLs no longer returned by default from List companies"
date: "2026-12-15"
tags: ["Deprecation", "Platform API", "Link"]
description: "The List companies endpoint will stop returning Link URLs by default. Use the new includeLinkUrls query parameter to request them."
authors: rachelcodat
---

Codat is changing the default response of the [List companies](/platform-api#/operations/list-companies) endpoint. From **2 April 2027**, or at the end of any longer notice period set out in your contract with Codat, whichever is later, the endpoint will no longer return each company's `redirect` or each connection's `linkUrl` unless you ask for them with the new `includeLinkUrls` query parameter. Your Codat account manager will confirm the date that applies to you.

<!--truncate-->

## What's changing

Today, every company returned by `GET /companies` includes two Link URLs:

- `redirect`: the Link URL for the company.
- `linkUrl`: the Link URL for each of the company's connections, in the `dataConnections` array.

With [one-time passwords becoming mandatory on all Link URLs](/updates/261211-link-url-otp-expiry-deprecation), every Link URL will always contain a one-time password (OTP). Returning these URLs from List companies would mean issuing an OTP for every company on every page of results, even though most of those URLs are never opened. That slows the endpoint down and creates live OTPs that are not needed.

To make List companies faster and to stop issuing OTPs that will not be used, we are making the two URLs opt-in:

- **Default:** `redirect` and `linkUrl` are left out of the List companies response.
- **With `includeLinkUrls=true`:** both URLs are returned, as they are today.

The `includeLinkUrls` parameter has been available since 1 December 2026, so you can adopt it before the default changes.

Endpoints for a single company or its connections are not affected and continue to return Link URLs: [Get company](/platform-api#/operations/get-company), [Create company](/platform-api#/operations/create-company), [Get connection](/platform-api#/operations/get-connection), [Create connection](/platform-api#/operations/create-connection) and [List connections](/platform-api#/operations/list-connections).

## Alternatives

You have two options if you need a Link URL:

- **Request the URL for one company when you need it (recommended).** Call [Get company](/platform-api#/operations/get-company) or [Get connection](/platform-api#/operations/get-connection) at the point you are ready to share the link. Link URLs expire, so a URL requested at the time of use is always valid.
- **Opt in on List companies.** Add `includeLinkUrls=true` to the request, for example `GET /companies?page=1&pageSize=100&includeLinkUrls=true`. The response is then the same as it is today.

## Action required

If you do not read `redirect` or `linkUrl` from the List companies response, then no action is required.

If you do read either URL from the List companies response:

- Find every place your integration reads `redirect` or `dataConnections[].linkUrl` from `GET /companies`.
- Either switch those calls to Get company or Get connection, or add `includeLinkUrls=true` to the List companies request.
- If you use a Codat SDK, or validate responses against the Codat OpenAPI specification, upgrade before the change date. The current [OpenAPI specification](https://github.com/codatio/oas) and the SDK versions below accept `includeLinkUrls` and treat `redirect` and `linkUrl` as optional on the List companies response. Earlier SDK versions can fail to read List companies responses that leave them out.

| SDK               | Python | TypeScript | C#                |
| :---------------- | :----- | :--------- | :---------------- |
| Platform          | 7.0.0  | 9.0.0      | 7.1.0             |
| Bank Feeds        | 14.0.0 | 11.0.0     | 9.1.0             |
| Lending           | 13.0.0 | 10.0.0     | Release to follow |
| Sync for Expenses | 10.0.0 | 10.0.0     | 8.1.0             |
| Sync for Payables | 11.0.0 | 12.0.0     | 11.1.0            |

If you have questions or need assistance, reach out to your dedicated Codat representative or contact our [support team](mailto:support@codat.io).

## Expected impact if no action is taken

From 2 April 2027, List companies responses will not contain `redirect` or `linkUrl` unless the request includes `includeLinkUrls=true`. An integration that reads these fields from the list will find them missing and will not be able to send businesses a Link URL from that response. Clients that validate strictly against an older SDK or schema may see errors when reading the response. Existing companies and their connections are unaffected and continue to sync, and all other fields in the response are unchanged.

The [managing companies guide](/using-the-api/managing-companies#filter-companies-by-metadata) also covers this change.
