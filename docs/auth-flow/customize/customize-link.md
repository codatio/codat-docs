---
title: "Customize Link settings in the Portal"
sidebar_label: Link settings in Portal
description: "Settings available to you to tailor Link to your authorization journey's needs"
banner_image: "/img/banners/link.png"
---

## Overview

Our Link settings allow you to configure the authorization process based on your data needs and white-label Link to suit your brand. You can customize these settings in the [Codat Portal](https://app.codat.io/) in **[Settings > Auth flow > Link](https://app.codat.io/settings/link-settings)**.

## Data connections

#### Sandbox integrations

Allow sandbox and test integrations to appear in the link flow.

Some integrations split their production and sandbox data into separate environments, each with its own unique credentials, e.g. QuickBooks Online. Enabling this feature would show both _QuickBooks Online_ and _QuickBooks Online Sandbox_ in the link flow. This would also include _Codat Sandbox_ integrations.

:::note Sandbox integrations in the auth flow

Sandbox integrations appear in the auth flow by default. You can override this behavior by appending the `link.showSandboxIntegrations` query parameter to the Link URL with a value of `true` or `false`.
:::

#### Integration categories

Select which types of integrations (accounting, banking, or commerce) you'd like customers to connect. You can make each integration type optional if you want your customers to be able to skip sharing it.

Before enabling these, you need to [set up one or more integrations](/core-concepts/integrations) for each integration type. Otherwise, the Link UI will display a blank 'Select your platform' page when companies attempt to link their accounting, banking, or commerce data.

For the Business documents integration type, you need to enable it in **Settings > Integrations > Other integrations**. You can also let your users know what files they should upload for each integration category by providing a description under **File upload**.

:::tip Banking integrations in the auth flow

You should only enable one of the banking integrations at a time. This ensures optimal use of Link, as each banking integration is [represented differently](/integrations/banking/overview#banking-integrations-in-the-authorization-flow) in the auth flow and may confuse the customer.
:::

:::tip Enable users without credentials

In your customer's organization, the person signing up through Codat may not have their credentials to hand. For example, it may be their accountant who actually logs into their accounting software.

To enable them to proceed and explore your product, make upfront authorization for different integration categories optional. Later, remind them to authorize or give them an option to share a Link URL or even a `mailto:` link.

:::

## Onboarding

#### Multi-entity support

Use this setting to let your customers authorize access to multiple companies within a single accounting software in the same connection flow. Enabling this will display an additional subsidiary selection step in the flow.

This setting is only relevant for integrations that allow their users to operate several subsidiaries within the same account. The screenshot below demonstrates the difference in the connection flow for multi-entity integrations with the setting toggled off (left) and on (right).

<img
  src="/img/auth-flow/multi-entity-setting-off-on.png"
  alt="A comparison screenshot that shows the difference of the connection flow with the multi-entity setting toggled off and on. Without the setting, the screen displays a dropdown list of multiple entities found in a NetSuite account, and it's only possible to select one entity. With the setting toggled on, the screen displays a checklist of multiple entities found in a NetSuite account and all entities are selected."
/>

#### File upload support email

Provide the email address your customers can contact when their files fail to submit in the [intelligent file upload](/spend-insights/resources/link-file) journey. Link always shows a message suggesting they contact you for support. If you set an email address, Link also displays a **Contact bank** button that opens a new email to that address. Use a single valid email address, or leave the field empty to show only the message.

#### File upload scheduling link

Provide a scheduling link, such as a Calendly page, that your customers can use to book a call for help exporting files from their software. When set, the intelligent file upload steps display a **Need assistance? Contact us** footer, and **Contact us** opens the link in a new tab. Use an `http` or `https` URL, or leave the field empty to hide the footer.

#### Manage connections

Let your customers review and manage their existing connections within Link. When enabled, companies that have already connected at least one platform see the manage connections screen when they open Link. The screen is only shown when Link is initialized with an `accessToken` for the company. You can also customize the title and subtitle of this screen.

#### Link expiry

Turn on **Link expiry** to make Link URLs single-use and set how long they stay valid. The default is 7 days, and you can choose between 1 and 14 days. The setting is in **[Settings > Auth flow > Link > Onboarding](https://app.codat.io/settings/link-settings/onboarding)** and the chosen period applies only to Link URLs generated after you change it. URLs that were already generated keep their original expiry. To learn more, see [Link URL expiry](/auth-flow/authorize-hosted-link#link-url-expiry).

#### Mobile support warning

Let your users know that some integrations are not optimized or will not connect via mobile when accessing the connection journey on mobile.

#### Secured by Codat

Toggle whether the _Secured by Codat_ logo is shown on your authorization flow.

#### Navigation bar

Toggle whether a navigation bar is displayed at the top of the Link flow. The bar color uses the secondary brand color you set in [Branding settings](/auth-flow/customize/branding#secondary-color).

#### Landing page

If enabled, an extra page will appear at the start of Link. The page's content is customizable, which is an excellent opportunity to explain the value of linking. You can customize the header and the body of the message. You can also add an optional data security panel with a title (up to 50 characters, inline Markdown such as emphasis and links) and body text (up to 500 characters, Markdown). The panel is only shown when at least one of them is set.

#### Company logo

Enable this setting to have the company logo set in [Branding settings](/auth-flow/customize/branding) displayed on the landing page of the Link flow. You must also have the [Landing page](/auth-flow/customize/customize-link#landing-page) setting enabled for this setting to take effect.

#### Left panel

Specify the messaging that appears on the left panel throughout the Link flow. This is an opportunity to clarify what the user is about to do. You can customize the header and the body of the message.

#### Data access consent

This is a mandatory field where you need to specify the message you want to display to companies when sharing data with you.

Optionally, you can add a message and a URL for terms and conditions you'd like your clients to read before they share their data with you.

The consent screen groups this messaging into five expandable sections. Each section has a header and a body of content, both of which you can customize for the accounting, banking, and commerce integration categories independently:

| Section             | Default header        |
| ------------------- | --------------------- |
| Purpose             | `Purpose`             |
| Access              | `Access`              |
| Account information | `Account information` |
| Platform data       | `Platform data`       |
| Retention           | `Retention`           |

Headers are plain text and limited to 50 characters. Leave a header field empty to use the default wording.

The Link settings in the Portal apply to the `en-US` locale. To set headers for other locales, or to override them at runtime, use the [custom text options](/auth-flow/customize/sdk-customize-code#custom-text) in the Link SDK.

#### Data type information

List the data you're going to collect for each of the integration categories (accounting, banking, or commerce). This informs the user which data types Codat will use after linking the data source.

:::tip Data types with Plaid

If you enabled Plaid as your banking integration, the information from this section will not be shown in Link. This is because Plaid provides their own list of data types within their auth flow.
:::

**Exit confirmation dialog**  
Customize the message your customers see if they cancel before completing the linking process.

**Invite company page**  
Once you provide your customers with a Link URL, they reach a page where they provide their company name and start the linking process. You can customize the header and the body of the message on that page.

## Client information

#### Help and support

Customize your help and support messages that are displayed throughout the Link flow.

#### Data security

Provide a link to your data security policy.

#### Terms and conditions content

Specify the message you'd like to display to companies if you have specific terms and conditions you'd like them to view before linking.

---

## Read next

- [Set up your company branding](/auth-flow/customize/branding)
