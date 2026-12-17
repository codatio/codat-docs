---
title: "Customize Link interface and behavior using SDK properties"
sidebar_label: "Manage Link in code"
description: "Exercise advanced programmatic control over user interface settings of the Link auth flow"
banner_image: "/img/banners/link.png"
---

## Overview

Most of the configuration for the auth flow is currently managed in <a href="https://app.codat.io/settings/" target="_blank">**Auth flow settings**</a> in the Codat Portal.

However, you can use the SDK's `options` property to override the settings set in the Portal and control them programmatically instead. This is useful if you want more control over the UI based on application-specific logic or want to vary it conditionally.

```js
function AuthFlow() {
  const onConnection = (connection) =>
    alert(`Connection: ${connection.connectionId}`);
  const onFinish = () => alert("On finish callback");

  const config = {
    companyId: "e0e0462f-d7f3-456f-b3e9-0b40afe0245e",
    options: {
      hideBorder: false,
      showLandingPage: true,
      showSandboxIntegrations: true,
      //theme: {...},
      //sourceTypes: {
      //  accounting: {...},
      //},
      //text: {...},
      enableAdditionalConsent: true,
      enableMultiEntityLinking: true,
      enableManageConnections: true,
      supportContactEmail: "support@example.com",
      codatSupportBookingUrl: "https://calendly.com/your-team/support",
      //nonce: "r4nd0mB4se64Val==",
    },
  };

  return (
    <div>
      <p>Click the button below to start authing.</p>

      <CodatLink {...config} />
    </div>
  );
}
```

:::caution Advanced functionality

As the `options` object overrides the Link settings set in the Portal, this may result in confusion about the source of truth for what users are seeing. Ensure you document and communicate your use of the `options` prop internally.
:::

## Properties

```js
<CodatLink
  companyId={companyId}
  onConnectionStarted={onConnectionStarted}
  onConnection={onConnection}
  onError={onError}
  onClose={onClose}
  onFinish={onFinish}
  options={{
    hideBorder: true,
    showLandingPage: true,
    showSandboxIntegrations: true,
    theme: {...},
    sourceTypes: {
      accounting: {...},
      banking: {...},
      commerce: {...},
    },
    text: {...},
    enableAdditionalConsent: true,
    enableMultiEntityLinking: true,
    enableManageConnections: true,
    supportContactEmail: "support@example.com",
    codatSupportBookingUrl: "https://calendly.com/your-team/support",
    nonce: "r4nd0mB4se64Val==",
  }}
/>
```

The `options` prop is optional and accepts an object containing the following optional properties:

| Property                   | Description                                                                                                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `nonModal`                 | ⚠️ **Deprecated**: Use `hideBorder` instead. <br/><br/> Behaves the same as `hideBorder`: removes the modal-styled border.                                                                                            |
| `hideBorder`               | Removes the modal-styled border. See [Non-modal styling](#non-modal-styling) below.                                                                                                                                   |
| `showLandingPage`          | Determines whether the user sees an extra landing page at the start of Link.                                                                                                                                          |
| `showSandboxIntegrations`  | Controls whether integrations that only connect Sandbox data appear for selection.                                                                                                                                    |
| `theme`                    | Contains options that control the visual appearance of the Link flow.                                                                                                                                                 |
| `sourceTypes`              | Controls which data source types (Accounting, Commerce, Banking, and Business Documents) the user can connect or upload files for.                                                                                    |
| `text`                     | Contains options that control what text the user sees. Supports Markdown.                                                                                                                                             |
| `enableAdditionalConsent`  | Determines whether the user sees an additional consent journey for further use cases.                                                                                                                                 |
| `enableMultiEntityLinking` | Allows users to authorize to multiple companies within a single accounting platform in one go for compatible integrations.                                                                                            |
| `enableManageConnections`  | Lets authenticated users who return with existing connections view and manage those connections within Link. See [Manage connections](#manage-connections) below.                                                     |
| `supportContactEmail`      | The email address users can contact for help when their files fail to submit. Overrides the file upload support email set in your Link settings. See [File upload support email](#file-upload-support-email) below.   |
| `codatSupportBookingUrl`   | A scheduling link users can open to book a call for help exporting files. Overrides the file upload scheduling link set in your Link settings. See [File upload scheduling link](#file-upload-scheduling-link) below. |
| `nonce`                    | A CSP nonce to apply to all `<style>` tags injected by the SDK so that styles aren't blocked by a strict Content Security Policy. See [CSP nonce](#csp-nonce) below.                                                  |

The object is applied **as the `CodatLink` component is mounted**, so doesn't support hot reloading. Modify the options and refresh the page to see the options reflected.

### Non-modal styling

By default, the Link component is designed to be presented in a modal. To override this:

- Set the `hideBorder` option to `true` to remove the modal-styled border.
- Omit the `onClose` callback to hide the close icon.

The `nonModal` option is deprecated and behaves the same as `hideBorder`. It does not hide the close icon.

You can see an [example of this on GitHub](https://github.com/codatio/sdk-link/tree/main/examples/non-modal).

### Landing page

When `showLandingPage` property is set to `true`, an extra page is displayed to the user at the start of the Link flow. When set to `false`, the user is directed straigt to the navigation page.

### Sandbox integrations

The `showSandboxIntegrations` property controls whether Sanbox integrations are displayed for selection. This should be set to `true` for test environments and `false` for live environments.

### Theme

Use the `colors` property of the `theme` option to set the hex value for the `primary` color for buttons, links, and loading animations.

### Source types

The `sourceTypes` option controls the source types the user can connect via the Link flow. Use the `accounting`, `banking`, `commerce`, and `businessDocuments` properties to indicate the desired source type.

For each source type, you can also configure the following properties:

- `optional`: this is a mandatory property. When set to `true`, the user can complete the flow without connecting an integration of the specified type or uploading relevant files.
- `enableIntegrations`: this is a mandatory property. When set to `true`, it enables the user to connect to an integration of the specified type.
- `enableFileUpload`: this is a mandatory property. When set to `true`, it allows the user to upload relevant documents. You must also enable the relevant file upload integrations in [Other integrations](https://app.codat.io/settings/integrations/other).
- `allowedIntegrations`: this is an optional property. By default, all configured integrations appear in Link. Add an array of the relevant [accounting](/integrations/accounting/overview#platform-keys), [banking](/integrations/banking/overview#platform-keys) or [commerce](/integrations/commerce/overview#platform-keys) platform keys to this property to filter the list of platforms displayed to the user during the authorization journey.
- `dataTypes`: this is an optional property. Add an array of data types that the user will be sharing with your company to display in the `Platform data` accordion on the consent screen. If not set, Link will use the configuration set in [Data access consent](https://app.codat.io/settings/link-settings/onboarding). This replaces the deprecated `accounting.dataAccess.dataTypes`, `banking.dataAccess.dataTypes`, and `commerce.dataAccess.dataTypes` text options.

:::tip Banking integrations in the auth flow
You should only have one of the banking integrations enabled at a time. This ensures optimal use of Link, as each banking integration is [represented differently](/integrations/banking/overview#banking-integrations-in-the-authorization-flow) in the auth flow and may confuse the customer.

:::

:::tip Enable users without credentials

In your customer's organization, the person signing up through Codat may not have their credentials to hand. For example, it may be their accountant who actually logs into their accounting software.

To enable them to proceed and explore your product, make upfront authorization for different integration categories optional. Later, remind them to authorize or give them an option to share a Link URL or even a `mailto:` link.

:::

### Custom text

Use the `text` property to override text displayed within the Link UI. For example, you can detect the language the user speaks and set the displayed text according to their locale. You can see a [simple example of this on GitHub](https://github.com/codatio/sdk-link/tree/main/examples/locales).

The property accepts Markdown, meaning you can add links, lists, tables, and more to all the text options, excluding `companyName` and `landing.dataSecurity.title`. You can override the following text options:

| Option                                                                                                                                                      | Type and description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `companyName`                                                                                                                                               | `string` <br/><br/> Your company name displayed on the final page of the flow before connecting an integration.                                                                                                                                                                                                                                                                                                                                                                                              |
| `landing.title`                                                                                                                                             | `string` _(accepts Markdown)_ <br/><br/>Landing page title displayed on the first page the user sees. <br/> Enable the landing page by setting `showLandingPage` to `true` or configuring it in [Link settings](https://app.codat.io/settings/link-settings/onboarding).                                                                                                                                                                                                                                     |
| `landing.subtitle`                                                                                                                                          | `string` _(accepts Markdown)_ <br/><br/>Landing page subtitle displayed on the first page the user sees. <br/> Enable the landing page by setting `showLandingPage` to `true` or configuring it in [Link settings](https://app.codat.io/settings/link-settings/onboarding).                                                                                                                                                                                                                                  |
| `landing.nextButton`                                                                                                                                        | `string` <br/><br/>Text displayed on the primary (continuation) button of the landing page. By default, this option is set to `Next`.                                                                                                                                                                                                                                                                                                                                                                        |
| `landing.dataSecurity.title`                                                                                                                                | `string` <br/><br/>Title of the optional data security panel at the bottom of the landing page. Plain text, up to 50 characters. <br/> The panel is only displayed when this or `landing.dataSecurity.subtitle` is set and the landing page is enabled. You can also set it in [Link settings](https://app.codat.io/settings/link-settings/onboarding).                                                                                                                                                      |
| `landing.dataSecurity.subtitle`                                                                                                                             | `string` _(accepts Markdown)_ <br/><br/>Body text of the optional data security panel at the bottom of the landing page, up to 500 characters. <br/> The panel is only displayed when this or `landing.dataSecurity.title` is set and the landing page is enabled. You can also set it in [Link settings](https://app.codat.io/settings/link-settings/onboarding).                                                                                                                                           |
| `main.title`                                                                                                                                                | `string` _(accepts Markdown)_ <br/><br/>Title displayed on the page where the user selects what source types to connect.                                                                                                                                                                                                                                                                                                                                                                                     |
| `main.subtitle`                                                                                                                                             | `string` _(accepts Markdown)_ <br/><br/>Subtitle displayed on the page where the user selects what source types to connect.                                                                                                                                                                                                                                                                                                                                                                                  |
| `accounting.fileUpload.subtitle`                                                                                                                            | `string` _(accepts Markdown)_ <br/><br/>Subtitle displayed on the accounting file upload page. <br/> To use this, enable the accounting file upload by setting the [source type option](/auth-flow/customize/sdk-customize-code#source-types) to `true` or by configuring it in [Other integrations](https://app.codat.io/settings/integrations/other).                                                                                                                                                      |
| `banking.fileUpload.subtitle`                                                                                                                               | `string` _(accepts Markdown)_ <br/><br/>Subtitle displayed on the banking file upload page. <br/> To use this, enable the banking file upload by setting the [source type option](/auth-flow/customize/sdk-customize-code#source-types) to `true` or by configuring it in [Other integrations](https://app.codat.io/settings/integrations/other).                                                                                                                                                            |
| `businessDocuments.fileUpload.subtitle`                                                                                                                     | `string` _(accepts Markdown)_ <br/><br/>Subtitle displayed on the business documents file upload page. <br/> To use this, enable the business documents file upload by setting the [source type option](/auth-flow/customize/sdk-customize-code#source-types) to `true` or by configuring it in [Other integrations](https://app.codat.io/settings/integrations/other).                                                                                                                                      |
| `accounting.consents.title`<br/>`banking.consents.title`<br/>`commerce.consents.title`                                                                      | `string` _(accepts Markdown)_ <br/><br/>Title displayed on the final flow page before connecting an accounting, banking or commerce platform. Accepts `{companyName}` and `{platformName}` replacements, such as `Connect your {platformName} account to {companyName}`.                                                                                                                                                                                                                                     |
| `accounting.consents.subtitle`<br/>`banking.consents.subtitle`<br/>`commerce.consents.subtitle`                                                             | `string` _(accepts Markdown)_ <br/><br/>Subtitle displayed on the final flow page before connecting an accounting, banking or commerce platform. Accepts `{companyName}` and `{platformName}` replacements, such as `Allow {companyName} to access your {platformName} data`.                                                                                                                                                                                                                                |
| `accounting.dataAccess.consent`<br/>`banking.dataAccess.consent`<br/>`commerce.dataAccess.consent`                                                          | ⚠️ **Deprecated**: Use `accounting.consents.termsAndConditions`, `banking.consents.termsAndConditions`, or `commerce.consents.termsAndConditions` instead. <br/><br/> `string` _(accepts Markdown)_ <br/><br/> Text displayed on the final flow page before connecting an accounting, banking or commerce platform, underneath the list of data types. If you want to display a terms and conditions link, add it here using Markdown.                                                                       |
| `accounting.consents.termsAndConditions`<br/>`banking.consents.termsAndConditions`<br/>`commerce.consents.termsAndConditions`                               | `string` _(accepts Markdown)_ <br/><br/>Text displayed on the final flow page before connecting an accounting, banking or commerce platform, underneath the list of data types. Use this to display terms and conditions links using Markdown.                                                                                                                                                                                                                                                               |
| `accounting.consents.purpose`<br/>`banking.consents.purpose`<br/>`commerce.consents.purpose`                                                                | `string` _(accepts Markdown)_ <br/><br/>Specifies the purpose of the data access. Accepts `{companyName}` and `{platformName}` replacements, such as `Allow {companyName} to access {platformName} data.`                                                                                                                                                                                                                                                                                                    |
| `accounting.consents.access`<br/>`banking.consents.access`<br/>`commerce.consents.access`                                                                   | `string` _(accepts Markdown)_ <br/><br/>Specifies the type of access to the data that's required (e.g., read and write). Accepts `{companyName}` and `{platformName}` replacements, such as `Allow {companyName} to access {platformName} data.`                                                                                                                                                                                                                                                             |
| `accounting.consents.accountInformation`<br/>`banking.consents.accountInformation`<br/>`commerce.consents.accountInformation`                               | `string` _(accepts Markdown)_ <br/><br/>Specifies the account information the user will be sharing with your company. Accepts `{companyName}` and `{platformName}` replacements, such as `Allow {companyName} to access {platformName} data.`                                                                                                                                                                                                                                                                |
| `accounting.consents.retention`<br/>`banking.consents.retention`<br/>`commerce.consents.retention`                                                          | `string` _(accepts Markdown)_ <br/><br/>Specifies the conditions for data retention. Accepts `{companyName}` and `{platformName}` replacements, such as `Allow {companyName} to access {platformName} data.`                                                                                                                                                                                                                                                                                                 |
| `accounting.consents.headers.purpose`<br/>`banking.consents.headers.purpose`<br/>`commerce.consents.headers.purpose`                                        | `string` <br/><br/>Header of the purpose section on the consent screen. Plain text, up to 50 characters. Defaults to `Purpose`.                                                                                                                                                                                                                                                                                                                                                                              |
| `accounting.consents.headers.access`<br/>`banking.consents.headers.access`<br/>`commerce.consents.headers.access`                                           | `string` <br/><br/>Header of the access section on the consent screen. Plain text, up to 50 characters. Defaults to `Access`.                                                                                                                                                                                                                                                                                                                                                                                |
| `accounting.consents.headers.accountInformation`<br/>`banking.consents.headers.accountInformation`<br/>`commerce.consents.headers.accountInformation`       | `string` <br/><br/>Header of the account information section on the consent screen. Plain text, up to 50 characters. Defaults to `Account information`.                                                                                                                                                                                                                                                                                                                                                      |
| `accounting.consents.headers.platformData`<br/>`banking.consents.headers.platformData`<br/>`commerce.consents.headers.platformData`                         | `string` <br/><br/>Header of the platform data section on the consent screen. Plain text, up to 50 characters. Defaults to `Platform data`. This section is only displayed if data types are configured for the source type.                                                                                                                                                                                                                                                                                 |
| `accounting.consents.headers.retention`<br/>`banking.consents.headers.retention`<br/>`commerce.consents.headers.retention`                                  | `string` <br/><br/>Header of the retention section on the consent screen. Plain text, up to 50 characters. Defaults to `Retention`.                                                                                                                                                                                                                                                                                                                                                                          |
| `accounting.dataAccess.nextButton`<br/>`banking.dataAccess.nextButton`<br/>`commerce.dataAccess.nextButton`                                                 | ⚠️ **Deprecated**: Use `accounting.consents.nextButton`, `banking.consents.nextButton`, or `commerce.consents.nextButton` instead. <br/><br/> `string` <br/><br/> Text displayed on the primary (continuation) button of the final flow page before connecting an accounting, banking or commerce platform. By default, this option is set to `Next`.                                                                                                                                                        |
| `accounting.consents.nextButton`<br/>`banking.consents.nextButton`<br/>`commerce.consents.nextButton`                                                       | `string` <br/><br/>Text displayed on the primary (continuation) button of the final flow page before connecting an accounting, banking or commerce platform. By default, this option is set to `Next`.                                                                                                                                                                                                                                                                                                       |
| `accounting.dataAccess.dataTypes`<br/>`banking.dataAccess.dataTypes`<br/>`commerce.dataAccess.dataTypes`                                                    | ⚠️ **Deprecated**: Use the `dataTypes` property in the <a href="https://docs.codat.io/auth-flow/customize/sdk-customize-code#source-types">Source types</a> configuration instead. <br/><br/> `array[string]` _(accepts Markdown)_ <br/><br/> List of requested data types displayed on the final flow page before connecting an accounting, banking or commerce software.                                                                                                                                   |
| `accounting.dataAccess.additionalConsent.title`<br/>`banking.dataAccess.additionalConsent.title`<br/>`commerce.dataAccess.additionalConsent.title`          | ⚠️ **Deprecated**: Use `accounting.additionalConsents.title`, `banking.additionalConsents.title`, or `commerce.additionalConsents.title` instead. <br/><br/> `string` _(accepts Markdown)_ <br/><br/> Title displayed on the page where the customer consents to the use of their accounting, banking or commerce data for an additional use case. <br/><br/> Ensure you set up the [source types](/auth-flow/customize/sdk-customize-code#source-types) to support the additional consent flow.             |
| `accounting.additionalConsents.title`<br/>`banking.additionalConsents.title`<br/>`commerce.additionalConsents.title`                                        | `string` _(accepts Markdown)_ <br/><br/> Title displayed on the page where the customer consents to the use of their accounting, banking or commerce data for an additional use case. <br/><br/> Ensure you set up the [source types](/auth-flow/customize/sdk-customize-code#source-types) to support the additional consent flow.                                                                                                                                                                          |
| `accounting.dataAccess.additionalConsent.subtitle`<br/>`banking.dataAccess.additionalConsent.subtitle`<br/>`commerce.dataAccess.additionalConsent.subtitle` | ⚠️ **Deprecated**: Use `accounting.additionalConsents.subtitle`, `banking.additionalConsents.subtitle`, or `commerce.additionalConsents.subtitle` instead. <br/><br/> `string` _(accepts Markdown)_ <br/><br/> Subtitle displayed on the page where the customer consents to the use of their accounting, banking or commerce data for an additional use case. <br/><br/> Ensure you set up the [source types](/auth-flow/customize/sdk-customize-code#source-types) to support the additional consent flow. |
| `accounting.additionalConsents.subtitle`<br/>`banking.additionalConsents.subtitle`<br/>`commerce.additionalConsents.subtitle`                               | `string` _(accepts Markdown)_ <br/><br/> Subtitle displayed on the page where the customer consents to the use of their accounting, banking or commerce data for an additional use case. <br/><br/> Ensure you set up the [source types](/auth-flow/customize/sdk-customize-code#source-types) to support the additional consent flow.                                                                                                                                                                       |

<details>
  <summary><b>Learn more about array custom text properties</b></summary>

Properties `accounting.dataAccess.dataTypes`, `banking.dataAccess.dataTypes`, and `commerce.dataAccess.dataTypes` are arrays because they control the bullet points displayed on the data access consent page of the Link flow.

Each item of the array is rendered as a separate bullet point and details the data types your customer is agreeing to let you access.

For example, if using Javascript, you can set these values as follows:

```javascript
// Set when initializing the object
const text : CodatTextOptions = {
  "companyName": "Polly's Profiteroles",
  "accounting.dataAccess.dataTypes": ["Accounts receivable information", "Accounts payable information", "Financial summary information"],
}

// Or set after initializing the object
text["accounting.dataAccess.dataTypes"] = ["Accounts receivable information", "Accounts payable information", "Financial summary information"];
```

In the Link flow, this will then be rendered as follows:

![A snippet of Codat's Link flow that reflects the values set in the code example as bullet points](/img/auth-flow/link-sdk-datatypes-array.png)

</details>

### Additional consent journey

You may need to request additional consent from your customer to use their previously shared financial data for a different purpose. For example, if the customer linked a platform to use your application's cash flow forecasting dashboard, you need additional consent from them if you want to use that data for a lending assessment.

To request additional consent, set the `enableAdditionalConsent` option to `true`. This will display an extra consent journey to the customers on their subsequent visits to the Link flow, as shown below.

![](/img/auth-flow/additional-consent-journey.png)

By default, this option is set to `false`. Next, use [custom text](/auth-flow/customize/sdk-customize-code#custom-text) to manage the content displayed to them during this journey.

## Multi-entity linking

You may want to enable your customers to authorize access to multiple companies within a single accounting platform in the same connection flow. This is relevant for integrations that allow their users to operate several subsidiaries within the same account.

To provide your customers with this option, set the `enableMultiEntityLinking` option to `true`. This will display additional subsidiary selection steps in the auth flow for the integrations that provide multi-entity support. By default, this option is set to `false`.

## Manage connections

Authenticated users who return to Link with existing connections can review and manage those connections within Link. Companies that have already connected at least one platform see the manage connections screen when they open Link.

To provide your customers with this option, set the `enableManageConnections` option to `true`. The screen is only shown when you initialize the SDK with an `accessToken` for the company, as described in [Authorize user](/auth-flow/authorize-embedded-link#authorize-user). If you don't set this option, Link uses the **Manage connections** setting from your [Link settings](/auth-flow/customize/customize-link#manage-connections), where you can also customize the screen's title and subtitle.

## File upload support email

When a user's files fail to submit in the [intelligent file upload](/spend-insights/resources/link-file) journey, Link shows a message suggesting they contact you for support. If a support email is set, Link also displays a **Contact bank** button that opens a new email to that address.

You can set the email in your [Link settings](/auth-flow/customize/customize-link#file-upload-support-email). To override it for a session, set the `supportContactEmail` option to a single valid email address. An invalid address fails validation when the component mounts: Link shows an error screen instead of the flow and calls `onError` with `userRecoverable` set to `false`. If no email is set, Link only displays the message.

## File upload scheduling link

You can let your customers book a call for help exporting files from their software. If a scheduling link is set, the intelligent file upload steps display a **Need assistance? Contact us** footer, and **Contact us** opens the link in a new tab.

You can set the link in your [Link settings](/auth-flow/customize/customize-link#file-upload-scheduling-link). To override it for a session, set the `codatSupportBookingUrl` option to an `http` or `https` URL. An invalid URL fails validation when the component mounts: Link shows an error screen instead of the flow and calls `onError` with `userRecoverable` set to `false`. If no link is set, Link does not display the footer.

## CSP nonce

If your app sets [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) headers, you can pass a `nonce` through the `options` prop so that every `<style>` tag the SDK injects carries that nonce. This lets you use a strict `style-src` directive instead of `unsafe-inline`.

### Usage example

Your server should generate a unique nonce for every request and expose it to the browser. Below is an example that uses a `<meta>` tag to do so:

```html
<!-- Rendered by the server on each request -->
<meta name="csp-nonce" content="r4nd0mB4se64Val==" />
```

Read the nonce in your frontend code and pass it to the SDK:

```js
const nonce =
  document.querySelector('meta[name="csp-nonce"]')?.getAttribute("content") ??
  undefined;

<CodatLink
  companyId={companyId}
  onConnection={onConnection}
  onError={onError}
  onClose={onClose}
  onFinish={onFinish}
  options={{ nonce }}
/>;
```

Then set your CSP header to allow styles carrying that nonce:

```
Content-Security-Policy:
  default-src 'self' *.codat.io;
  script-src  'self' *.codat.io;
  style-src   'self' 'nonce-r4nd0mB4se64Val==' *.codat.io;
  font-src    'self' *.codat.io;
  connect-src 'self' *.codat.io;
  img-src     'self' *.codat.io;
```

#### Backwards compatibility

Omitting the `nonce` option continues to work exactly as before. Consumers who don't set CSP headers or who are happy with `unsafe-inline` don't need to change anything.

#### Mount-time behavior

The SDK reads the `nonce` value once when the component mounts. If your app rotates nonces (for example, on single-page app navigation), you must unmount and remount the SDK component with the new nonce value.

### Migrate from `unsafe-inline`

If you currently allow `style-src 'unsafe-inline'` for the SDK, follow these steps to move to nonce-based CSP:

1. Configure your server to generate a cryptographically random nonce for each request.
2. Expose the nonce to the frontend, for example, via a `<meta>` tag or a server-rendered variable.
3. Pass the nonce to the SDK through `options.nonce`.
4. Update your CSP header and replace `style-src 'unsafe-inline'` with `style-src 'nonce-<value>'`.
5. Verify that the SDK renders correctly and no CSP violations appear in the browser console.

---

## Read next

- [Manage Link settings in Portal](/auth-flow/customize/customize-link)
- [Manage branding settings in Portal](/auth-flow/customize/branding)
- [Use the Connections SDK in your app](/auth-flow/optimize/connection-management)
