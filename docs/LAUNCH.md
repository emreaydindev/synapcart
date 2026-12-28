# SynapCart launch checklist

Everything left before SynapCart is public on the App Store and Google Play. Work from top to bottom: later sections depend on earlier ones. Tick items here as they are done.

Written 26 December 2026, updated 28 December 2026. Store rules and prices change, so check the linked page before relying on a number.

**Who:** 🧑 only the owner can do it (accounts, money, legal). 💻 code change.

## Where things stand

| Part | State |
|---|---|
| Backend code | Ready. Tests pass. |
| Staging API and website | Live |
| Production API and website | Live. **The assistant and all email are off** until the Gemini, SerpAPI and Resend keys are set (section 5) |
| iOS and Android apps | Feature-complete. Never tested with real store purchases or real push. |
| Google Play | Internal testing is live for two testers. Both subscriptions are active. The store listing and forms are partly done (section 8); nothing has been sent for review. |
| App Store | Paused by the owner. Assume not started. |

## 1. Must be built before submission 💻

Both stores have rules the apps don't meet yet.

- [x] **AI consent screen.** Before the first message, say that chat messages go to Google Gemini and that search terms go to SerpAPI, and ask for permission. Apple guideline 5.1.2(i) requires explicit permission before personal data is shared with third-party AI. Needed on iOS and Android, in Turkish and English, with a way to withdraw it in Profile.
- [x] **"Report this answer".** A button on each assistant answer that sends a report to the backend or the support inbox. Google Play's [AI-generated content policy](https://support.google.com/googleplay/android-developer/answer/13985936) requires reporting inside the app.
- [ ] **Read the reported answers regularly** 🧑. Reports are stored in the `answer_reports` table; the command to list them is in `backend/CLAUDE.md`. Nothing emails you when one arrives.
- [x] **English legal pages.** `/en/privacy`, `/en/terms`, `/en/support` and `/en/delete-account`; the apps open the page in their own language.

Strongly recommended for version 1.0:

- [x] **Limit price alerts per Premium user:** 10 active alerts.
- [x] **Crash reporting** with Firebase Crashlytics in both apps. It starts working once the Firebase files are in place (section 6).
- [x] **Login token in the iOS Keychain.**
- [x] **English emails, reset page and server messages.**
- [x] **Email verification.** A free account must confirm its address before its first message. Premium accounts are exempt.
- [x] **Minimum-version check.** `MIN_IOS_VERSION` and `MIN_ANDROID_VERSION` in `backend/wrangler.jsonc` make older apps ask for an update.

## 2. Decide costs and capacity 🧑

What one user action costs:

| Action | Gemini calls | SerpAPI searches |
|---|---|---|
| A shopping message | 3 (route, keywords, answer) | 1 |
| An off-topic message | 1 | 0 |
| A comparison | 1 | 0 |
| One active price alert | 0 | about 30 a month |

Limits you will meet, in the order you will probably meet them:

| Limit | Value | What it means |
|---|---|---|
| SerpAPI free plan | [250 searches a month](https://serpapi.com/pricing) | Enough for testing only |
| Resend free plan | 100 emails a day, 3,000 a month | Sign-ups, password resets and account deletions. **More than 100 sign-ups in a day means new users can't verify.** |
| Workers Free | [10 ms CPU per request](https://developers.cloudflare.com/workers/platform/limits/) | Password hashing and Apple certificate checks are close to this |
| Price-alert job on Workers Free | about 165 alerts a day | 11 runs × 15 alerts |
| Workers Free | 100,000 requests a day | Far away at launch |

- [ ] **Check that Premium makes money.** `Configuration.storekit` has a test price of 59.99 a month. SerpAPI's [100,000-search plan](https://serpapi.com/high-volume) is listed at $725 a month, about $0.007 a search. A Premium user who sends all 100 messages every day uses 3,000 searches a month, about $22, before Gemini costs and the store's commission. Ten active alerts add about 300 searches, about $2 a month. Either raise the price or lower the limits. The limits are in `backend/src/services/plan.ts`; the website and both paywalls repeat them.
- [ ] Choose the SerpAPI plan. Example: 1,000 users sending 3 messages a day need about 90,000 searches a month.
- [ ] Turn on billing for the Gemini API project and set a budget alert. Check [current prices](https://ai.google.dev/gemini-api/docs/pricing) for `gemini-3.5-flash-lite` and `gemini-3.6-flash`.
- [ ] Set a usage alert in SerpAPI and Resend.
- [ ] Move to **Workers Paid** (recommended). Then set `PASSWORD_ITERATIONS` to `100000` and raise `JOB_BATCH_SIZE` in `backend/wrangler.jsonc`.
- [ ] Decide the launch countries, final prices, and whether there is a free trial.

## 3. Accounts and legal 🧑

- [ ] Apple Developer Program membership. Note the **Team ID**.
- [ ] App Store Connect: accept the **Paid Apps Agreement** and fill in tax and bank details. Subscriptions don't work without it, not even in the sandbox.
- [x] Google Play Console account.
- [ ] Google Play **payments profile** (merchant account) with tax and bank details.
- [ ] If the Play account is personal and was created after 13 November 2023: a closed test with at least 12 testers for 14 days in a row is required before production ([Google's rule](https://support.google.com/googleplay/android-developer/answer/14151465)). **Start this early; it sets the earliest Android date.**
- [ ] EU trader status in both stores (Digital Services Act), if you sell in the EU. Trader contact details are shown publicly.
- [x] The legal **data controller** is Emre Aydın, as a person (`controller` in `web/lib/site.ts`). The policy shows no postal address yet; ask about it in the legal review below.
- [ ] Make `support@synapcart.emreaydin.dev` receive mail and test it. The address is already public on the website and in Google Play, but mail to it bounces. Cloudflare Email Routing (free) can forward it; the main domain already uses it.
- [ ] Have someone qualified read the privacy policy and terms, in both languages, and decide which language prevails if they differ (KVKK, GDPR, sending data abroad, distance selling).
- [ ] Check that SerpAPI's and Google Shopping's terms allow showing results in a commercial app.
- [ ] Check that the name "SynapCart" is free in both stores and as a trademark.

## 4. Merge the code

- [x] Merge PR 1 in `synapcart_backend`, `synapcart_web` and `synapcart_mobile`, using **Create a merge commit** (not squash).
- [x] In each repo, change PR 2's base to `main`, mark it ready, and merge it the same way.
- [x] Merge PR 1 in `synapcart`, then the pull request that brings PR 2's docs to `main`.
- [x] Before merging, add the GitHub secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` to the backend and web repos. Without them the staging deploy that runs after a merge fails.
- [ ] Protect `main` in all four repos and require the CI checks.
- [ ] Add required reviewers to the GitHub environment `production`, so a tag can't deploy without approval.

## 5. Production server

### Cloudflare 🧑

- [x] The id of the database `synapcart-prod` is in `backend/wrangler.jsonc`.

- [ ] Set each production secret with `npx wrangler secret put NAME --env=""`:
  - [x] `SECRET_KEY`: new, random, at least 32 characters, different from staging
  - [ ] `GEMINI_API_KEY`
  - [ ] `SERP_API_KEY`
  - [ ] `RESEND_API_KEY`
  - [x] `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON`
  - [x] `PLAY_RTDN_TOKEN`: long and random
  - [x] `FIREBASE_SERVICE_ACCOUNT_JSON`
  - [ ] Optional: `APPLE_ISSUER_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` (faster subscription updates)
- [ ] Use separate Gemini and SerpAPI keys for staging and production, so testing can't use up the production quota.
- [x] Apply the migrations and deploy the API (in `synapcart_backend`):

```bash
npm run db:migrate:prod && npm run deploy:prod
```

- [x] Deploy the website (in `synapcart_web`):

```bash
npm run deploy
```

- [x] `synapcart.emreaydin.dev` is served by the Worker, not Vercel.
- [x] Check that the API answers:

```bash
curl https://api.synapcart.emreaydin.dev/api/v1/health
```

- [ ] Disconnect the `synapcart_web` repo from Vercel (it still builds every push), then delete the old Vercel site (`synapcart-web.vercel.app` is still online) and the old Render service and database.

- The hourly job (price alerts, Apple subscription refresh) runs only in production. Workers Free allows 5 cron triggers per account, so staging has none.

### Email 🧑

- [ ] Verify `synapcart.emreaydin.dev` in Resend: SPF, DKIM and DMARC records.
- [ ] Move Resend to a paid plan before launch, or watch the 100-a-day limit closely. If email stops working, set `REQUIRE_EMAIL_VERIFICATION` to `"false"` in `backend/wrangler.jsonc` and deploy, so new users aren't locked out.
- [ ] Send a verification, a password reset and an account deletion email, in Turkish and English, to Gmail, Outlook and iCloud. Check that they don't land in spam.

### Safety

- [ ] Move the keys in `synapcart_secrets/` to a password manager. The folder is gitignored; never commit it, because this repo is public.
- [ ] Practise a D1 Time Travel restore on staging once, and write down the steps.
- [ ] Set an uptime check on `/api/v1/health` and on the website.
- [ ] Set a Cloudflare alert for Worker errors.

## 6. Firebase and push 🧑

- [x] Android app `com.neilb.synapcart` in Firebase, with `google-services.json` in `mobile/app/` (gitignored).
- [ ] iOS app with the same id. Put `GoogleService-Info.plist` in `mobile/iosApp/SynapCart/Resources/`.
- [ ] Upload an **APNs Auth Key** (.p8) under Project settings → Cloud Messaging.
- [ ] Turn on **Crashlytics** for both apps, cause a test crash in a TestFlight and an internal-testing build, and check that readable reports arrive.
- [ ] Give the backend service account permission to send Cloud Messaging messages.
- [ ] Send a real price alert to a real iPhone and a real Android phone. Tapping it must open the product.

## 7. iOS

The detailed steps are in `mobile/docs/IOS_RELEASE.md`.

### Set up 🧑

- [ ] Register the App ID `com.neilb.synapcart` with Push Notifications and Associated Domains.
- [ ] Put the Team ID in `mobile/iosApp/project.yml` and in `web/public/.well-known/apple-app-site-association` (twice), then deploy the website.
- [ ] Create the app in App Store Connect. Put its numeric Apple ID in `APPLE_APP_ID` (backend, both environments) and in `appStoreUrl` and `appStoreId` (`web/lib/site.ts`).
- [ ] Create the subscription group with `synapcart_premium_monthly` and `synapcart_premium_yearly`: prices, Turkish and English names, and a review screenshot.
- [ ] Set the App Store Server Notifications **V2** URLs for production and sandbox, and send a test notification.
- [ ] Create an App Store Connect API key for fastlane. Add the GitHub secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_CONTENT`, `APPLE_TEAM_ID` and `GOOGLE_SERVICE_INFO_PLIST`.

### Test on a real iPhone (TestFlight)

- [ ] Register, verify the email, onboarding, chat, product, favorite, compare, profile
- [ ] Buy monthly and yearly, restore, cancel, let it expire, refund
- [ ] The password reset link in an email opens the app
- [ ] Sign out, sign in with another account: Premium must not move to it
- [ ] Delete the account inside the app
- [ ] No network, slow network, app sent to the background during an answer
- [ ] Turkish and English; largest text size; VoiceOver; the oldest supported system (iOS 17) and a small iPhone

### Listing and submission

- [ ] Name, subtitle, description, keywords, category, copyright, in Turkish and English
- [ ] iPhone 6.9" screenshots in both languages ([current sizes](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications))
- [ ] Privacy policy URL `/privacy`, support URL `/support` (for the English listing `/en/privacy`, `/en/support`)
- [ ] The description or EULA field links to the terms of use (required for subscriptions)
- [ ] App Privacy answers match `PrivacyInfo.xcprivacy` and the privacy policy, including crash data (not linked to the user)
- [ ] Age rating questionnaire, including the AI questions
- [ ] Review notes: a working demo account with Premium, and what the assistant does
- [ ] Attach **both subscriptions** to the first version. They are reviewed together with it.
- [ ] Choose manual release, so you control the moment it goes live

## 8. Android

### Set up 🧑

- [x] The upload key and `keystore.properties` are in `synapcart_secrets/` (gitignored). Copy `keystore.properties` to `mobile/` to build a release.
- [ ] **Back up the upload key and its passwords** in a password manager. They exist only on one Mac.
- [x] Create the app in Play Console and turn on Play App Signing.
- [x] The **app-signing** SHA-256 is in `web/public/.well-known/assetlinks.json` and live.
- [x] The subscription `synapcart_premium` has active base plans `monthly` (₺149.99 in Turkey) and `yearly` (₺1,499.99). Google converts the price elsewhere.
- [ ] Check that `play-billing-service` (Play Console → Users and permissions) may view financial data and manage orders and subscriptions. It is an active user, but its permissions were not checked.
- [ ] Real-time developer notifications: the topic `play-rtdn` exists and Play sends to it. Still missing: a **push subscription** on that topic (no expiry) whose endpoint is the URL in `synapcart_secrets/play-rtdn-endpoint.txt`. Then send a test notification from Play Console. Without it, renewals and cancellations reach the server late.
- [ ] Add license testers.

### Build and test

- [ ] Raise `versionCode` in `mobile/app/build.gradle.kts` for every upload, then build (in `synapcart_mobile`):

```bash
./gradlew :app:bundleRelease
```

- [x] Upload `app/build/outputs/bundle/release/app-release.aab` to **internal testing**.
- [ ] Install it from Play on a real phone. Purchases only work in builds installed from Play.
- [ ] Repeat the iOS test list on a real phone. Also test Android 7 (API 24) and Android 16, the back gesture, TalkBack, and a purchase that stays pending.
- [ ] Read the Play pre-launch report and fix crashes.
- [ ] Run the closed test (12 testers for 14 days, if it applies), then apply for production access.

### Listing and forms

- [x] Title, short and full description, in Turkish and English (`design/store/android/*/listing.md`)
- [x] Icon, feature graphic and five phone screenshots per language, in the Play Console asset library
- [ ] Decide which store pictures to declare as made with AI, on the listing's Review step. The two banners and the products in the screenshots were drawn by code an AI wrote.
- [x] Contact email and website, category Shopping
- [x] Privacy policy URL, content rating, ads (none), health, government, financial features, advertising ID
- [ ] App access: a demo account for the reviewers. Do this once the API keys work, because the account must be verified and the assistant must answer. The next two items stay locked until then.
- [ ] Target audience: 18 and over
- [ ] **Data safety**: filled in and saved as a draft; submit it after the target audience is set.
- The rating answers say the app doesn't promote alcohol, tobacco, weapons or adult products. `backend/src/lib/restricted.ts` and the router prompt enforce that. `POST /chat/compare` takes its products from the request and is not filtered.

## 9. Website

- [x] The support email and data controller are live.
- [ ] The App Store ID is live (section 7).
- [x] The store badges are hidden until launch.
- [ ] On the day each app is public, set `appStoreLive` or `playStoreLive` to `true` in `web/lib/site.ts` and deploy.
- [ ] Use the official Google Play badge artwork.
- [ ] `/.well-known/assetlinks.json` and `/.well-known/apple-app-site-association` open as JSON on the production domain.
- [ ] Email verification, password reset and account deletion work from start to finish on the production domain.

## 10. Release day

- [ ] Server and website first, then the apps. Old app versions must keep working with the new server.
- [ ] Tag the released commit in every repo (`v1.0.0`). In the backend and web repos, a `v*` tag deploys to production.
- [ ] iOS: release, using phased release for later updates.
- [ ] Android: start at 20%, wait 2–3 days, read crashes and reviews, then go to 100%.
- [ ] Buy a subscription with a real card on both stores, check that Premium turns on, then refund it.
- [ ] If the server version is bad, go back (the database is not rolled back, so migrations must work with the previous version):

```bash
npx wrangler rollback --env=""
```

## 11. The first weeks

- [ ] Daily: Worker errors, SerpAPI and Gemini usage and cost, crashes, support inbox, store reviews.
- [ ] Compare active subscriptions in the stores with Premium users in the database.
- [ ] Check that price alerts are not falling behind (more than about 165 active alerts on Workers Free).
- [ ] Watch for Gemini model shutdowns ([deprecations](https://ai.google.dev/gemini-api/docs/deprecations)).

## Later

- [ ] UI tests for both apps, and tests for the website's reset and deletion pages
- [ ] A separate app id for staging, so both versions fit on one phone
- [ ] Sign in with Apple and Google
