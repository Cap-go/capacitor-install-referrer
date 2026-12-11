# @capgo/capacitor-install-referrer

Find out where an install came from: Google Play Install Referrer on Android and Apple AdServices attribution on iOS, behind one call. Attribute installs to campaigns without a full MMP SDK.

<a href="https://capgo.app/?ref=plugin_install_referrer"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-install-referrer" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_install_referrer">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_install_referrer) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-install-referrer` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-install-referrer to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_install_referrer) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_install_referrer)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-install-referrer/main/assets/github-social-preview.png" alt="@capgo/capacitor-install-referrer for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **One call**: `getReferrer()` returns native install attribution details.
- **Android**: reads the Google Play Install Referrer, including the referrer string and timestamps.
- **iOS**: returns an Apple AdServices attribution token.
- **Apple Search Ads**: set `fetchAppleAttribution` to also fetch Apple's attribution payload.
- **Platforms**: iOS and Android. Not available on web.

Capacitor plugin for install attribution. Android reads Google Play Install Referrer, and iOS uses Apple AdServices attribution tokens with optional Apple Search Ads attribution lookup.

Compatible with Capacitor 9.

## Platform behavior

- Android returns the Play install referrer string, click timestamp, install timestamp, and instant experience flag.
- iOS returns an AdServices attribution token. Set fetchAppleAttribution to true to ask Apple for the attribution payload directly from native code.
- iOS does not provide a generic App Store install referrer equivalent to Google Play. Apple AdServices covers Apple Search Ads attribution.
- Web is unavailable and rejects the call.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-install-referrer` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

~~~bash
bun add @capgo/capacitor-install-referrer
bunx cap sync
~~~

## Usage

~~~ts
import { InstallReferrer } from '@capgo/capacitor-install-referrer';

const result = await InstallReferrer.getReferrer();

if (result.platform === 'android') {
  console.log(result.referrer);
}

if (result.platform === 'ios') {
  console.log(result.attributionToken);
}
~~~

Fetch the Apple attribution payload from iOS native code:

~~~ts
const result = await InstallReferrer.getReferrer({
  fetchAppleAttribution: true,
  appleAttributionRetryCount: 3,
  appleAttributionRetryDelayMs: 5000,
});

console.log(result.appleAttribution);
~~~

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.*.* | v9.*.* | Yes |
| v8.*.* | v8.*.* | On demand |
| v7.*.*         | v7.*.*                  | On demand  |
| v6.*.*         | v6.*.*                  | No         |

## Migrating from v8 to v9

v9 of `@capgo/capacitor-install-referrer` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-install-referrer@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

APIs that were deprecated in v8 are removed in v9:

- `GetReferrer()` (the cap-play-install-referrer alias): use `getReferrer()`.

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-appsflyer`](https://github.com/Cap-go/capacitor-appsflyer) ([docs](https://capgo.app/docs/plugins/appsflyer/)) — Need more than Reading app install attribution / referrer metadata on Android (Google Play Install Referrer) and iOS (Apple AdServices)? `@capgo/capacitor-appsflyer` includes this plus Full AppsFlyer MMP analytics, OneLink deferred deep linking, cross-channel attribution, ad revenue/IAP validation, and partner sharing filters.

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`getReferrer(...)`](#getreferrer)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Base API for retrieving install referrer and attribution details.

### getReferrer(...)

```typescript
getReferrer(options?: GetReferrerOptions | undefined) => Promise<GetReferrerResult>
```

Returns native install attribution details.

Android reads the Google Play Install Referrer API.
iOS returns an Apple AdServices attribution token and can optionally fetch Apple's attribution payload.

| Param         | Type                                                              |
| ------------- | ----------------------------------------------------------------- |
| **`options`** | <code><a href="#getreferreroptions">GetReferrerOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#getreferrerresult">GetReferrerResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<PluginVersionResult>
```

Returns the platform implementation version marker.

**Returns:** <code>Promise&lt;<a href="#pluginversionresult">PluginVersionResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### Interfaces


#### GetReferrerResult

Install referrer and attribution details returned by the native platform.

| Prop                               | Type                                                                      | Description                                                                                                                   | Since |
| ---------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`platform`**                     | <code>string</code>                                                       | Platform that produced the result. Android returns android; iOS returns ios.                                                  | 8.0.0 |
| **`referrer`**                     | <code>string</code>                                                       | Android only. Raw Google Play install referrer string.                                                                        | 8.0.0 |
| **`clickTimestampSeconds`**        | <code>number</code>                                                       | Android only. Client-side click timestamp in seconds.                                                                         | 8.0.0 |
| **`installBeginTimestampSeconds`** | <code>number</code>                                                       | Android only. Client-side install begin timestamp in seconds.                                                                 | 8.0.0 |
| **`googlePlayInstantParam`**       | <code>boolean</code>                                                      | Android only. True when the user launched your app's instant experience.                                                      | 8.0.0 |
| **`attributionToken`**             | <code>string</code>                                                       | iOS only. Apple AdServices attribution token. Send this token to your backend, MMP, or Apple's AdServices API within its TTL. | 8.0.0 |
| **`appleAttribution`**             | <code><a href="#appleattributionrecord">AppleAttributionRecord</a></code> | iOS only. Apple AdServices attribution payload when fetchAppleAttribution is true.                                            | 8.0.0 |


#### AppleAttributionRecord

Install attribution values returned by Apple AdServices.

Apple may add fields over time, so unknown keys are preserved.

| Prop              | Type                 | Description                                                           | Since |
| ----------------- | -------------------- | --------------------------------------------------------------------- | ----- |
| **`attribution`** | <code>boolean</code> | True when Apple found a matching Apple Search Ads attribution record. | 8.0.0 |


#### GetReferrerOptions

Options for reading install attribution.

| Prop                               | Type                 | Description                                                                                                                                                                                                                  | Default            | Since |
| ---------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----- |
| **`fetchAppleAttribution`**        | <code>boolean</code> | iOS only. When true, the plugin sends the AdServices attribution token to Apple and returns the attribution payload in appleAttribution. Leave this false when you want to send attributionToken to your own backend or MMP. | <code>false</code> | 8.0.0 |
| **`appleAttributionRetryCount`**   | <code>number</code>  | iOS only. Number of times to retry Apple's attribution endpoint after a 404 response. Apple can return 404 when the token is valid but attribution data is not ready yet.                                                    | <code>3</code>     | 8.0.0 |
| **`appleAttributionRetryDelayMs`** | <code>number</code>  | iOS only. Delay between Apple attribution retries, in milliseconds.                                                                                                                                                          | <code>5000</code>  | 8.0.0 |


#### PluginVersionResult

Plugin version payload.

| Prop          | Type                | Description                                                 |
| ------------- | ------------------- | ----------------------------------------------------------- |
| **`version`** | <code>string</code> | Version identifier returned by the platform implementation. |

</docgen-api>
