# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is the **umbrella repo** for SynapCart, an AI-assisted shopping assistant (BTK competition project). It holds no application code, only git submodules, `design/` assets (logo, `design/screenshots/`), `docs/` and the README. Each submodule is its own GitHub repo with its own CLAUDE.md:

| Path | Repo | Stack |
|---|---|---|
| `backend/` | `synapcart_backend` | Cloudflare Worker (TypeScript, Hono), D1, Gemini REST, SerpAPI, Resend email, Cron Triggers |
| `mobile/` | `synapcart_mobile` | Kotlin Multiplatform `shared/` (Ktor, kotlinx.serialization, DataStore), SwiftUI iOS app (StoreKit 2, Firebase Messaging), Compose Android app (Hilt, Play Billing, FCM) |
| `web/` | `synapcart_web` | Next.js (App Router) on Cloudflare Workers via OpenNext: landing, legal, support, account deletion, password reset |

```bash
git submodule update --init --recursive   # fetch all modules
```

The repos may also be cloned next to the submodules as `synapcart_backend/`, `synapcart_mobile/` and `synapcart_web/`; those folders and `synapcart_secrets/` are gitignored here.

Make code changes in the submodule's own repo. Commits here only bump submodule pointers (for example "chore: sync submodules") or change the README, `docs/` and `design/`. To bump pointers without checking the submodules out, run `git update-index --cacheinfo 160000,<sha>,backend` (likewise for `mobile` and `web`).

## Roadmap

- `docs/LAUNCH.md` is everything left before publishing on the App Store and Google Play. Tick items off there as they are done.
- `docs/ROADMAP.md` holds the phase status, the owner's decisions and the setup notes for cloud sessions.

## How the pieces connect

- **Domains:**

  | | Production | Staging |
  |---|---|---|
  | Website | `https://synapcart.emreaydin.dev` | `https://staging.synapcart.emreaydin.dev` |
  | API | `https://api.synapcart.emreaydin.dev` | `https://staging-api.synapcart.emreaydin.dev` |

  These are Workers Custom Domains in each repo's `wrangler.jsonc`. Locally, the backend runs on port **8001**: `npm run dev -- --port 8001`.
- **API:** everything is under `/api/v1` (`/auth`, `/chat`, `/favorites`, `/user`, `/billing`, `/health`).
  - Agent chat uses the SSE endpoint `POST /api/v1/chat/agent/{id}/stream`, whose `{status, analysis, products}` events the shared KMP client parses (`SynapCartApi.streamAgent`). The stream and the non-streaming route run the same agent (`backend/src/services/agent.ts`), and only the final answer is saved.
  - Keep the event field names stable.
- **Auth:**
  - JWTs (HS256, 7 days, `sub` = email) embed `token_version`. A reset or password change bumps it, which revokes every token.
  - The shared client clears the session on any authenticated 401 and fires `SessionEvents.expired`, and both apps return to Login.
  - A free account must verify its email (`POST /auth/verify-email`, web `/verify-email`) before the assistant answers. `/user/me` returns `needs_email_verification`, and `REQUIRE_EMAIL_VERIFICATION` in the backend switches it off.
- **Languages:** the server answers errors in the language of `Accept-Language` (Turkish by default). Emails follow the user's language and link to `/…` or `/en/…` on the website.
- **App versions:** `GET /app-config` returns the oldest supported version per platform; older apps show only an update screen.
- **Crash reports:** Firebase Crashlytics in both apps, off in debug builds and without the Firebase config files.
- **Plans and quota:**
  - `backend/src/services/plan.ts` is the source of truth. Free has 5 messages per day (UTC), 3 products, flash-lite and the 10 newest chats. Premium has 100 per day, 8 products, `PREMIUM_ANALYST_MODEL`, unlimited history, 10 price alerts and compare.
  - Limit errors are HTTP 402 `{detail, code}` with `quota_exceeded`, `premium_required` or `history_locked`, and both apps open their paywall on them. Others are 403 `email_unverified` and `ai_consent_required`, and 409 `alert_limit`.
  - The numbers also appear in `web/lib/site.ts`, the Android strings and the iOS paywall table; change them together.
- **AI consent and reports:**
  - Nothing goes to Gemini or SerpAPI until the user agrees (Apple guideline 5.1.2(i)). The server refuses with 403 `ai_consent_required`, and both apps ask before the first message or comparison. Profile withdraws it with `PATCH /user/me {ai_consent}`.
  - The consent text (Android strings) and the providers in the web privacy policy (`app/(tr)/privacy` and `app/(en)/en/privacy`) must list the same recipients and data; change them together.
  - Every AI answer has a "Report this answer" button that posts to `/chat/reports` (Google Play's AI-generated content policy).
- **Billing:** `plan_source` (`apple` or `google`) records the store, and one store's inactive subscription never downgrades the other's active one.
  - **iOS:** StoreKit 2 products `synapcart_premium_monthly`/`_yearly`, with `appAccountToken` set to the user id. The app sends the signed transaction to `POST /billing/apple/verify`, and the backend verifies the x5c chain against the pinned Apple Root CA G3. The app finishes the transaction only after the server accepts it. App Store Server Notifications V2 go to `/billing/apple/notifications`.
  - **Android:** Play `synapcart_premium` with `obfuscatedAccountId` set to the user id, verified at `POST /billing/google/verify`. RTDN goes to `/billing/google/rtdn?token=`.
- **Price alerts:**
  - `PATCH /favorites/{id}` sets `target_price` (Premium, at most 10).
  - Both apps register FCM tokens with `POST /user/me/device-token {token, platform}`.
  - The backend's hourly Cron Trigger (`src/jobs/priceCheck.ts`) checks each alert about once a day and sends FCM HTTP v1 pushes with an APNs payload. The data is `{type, favorite_id, link, price}`, and tapping the notification opens that product.
  - Without the Firebase config files (`google-services.json` / `GoogleService-Info.plist`) or `FIREBASE_SERVICE_ACCOUNT_JSON`, push is a no-op.
- **Password reset** crosses all three:
  1. The backend emails `{APP_FRONTEND_URL}/reset-password?token=…` through Resend.
  2. The web page POSTs to `/api/v1/auth/reset-password` through its `/api` rewrite.
  3. On iOS, the AASA file makes that link open the app's reset screen. Android App Links and the `synapcart://reset-password` scheme do the same on Android.
- **Account deletion:** the web `/delete-account` page handles `/auth/delete-request` and `/auth/delete-confirm` (the stores' web deletion URL). Both apps delete in-app with `DELETE /user/me`, which App Store Guideline 5.1.1(v) requires.
- **API changes:** when you change an API response shape, update the backend route, the shared DTOs in `mobile/shared/.../data/model/Models.kt` and, for auth, reset or deletion, the web pages together.

## Adding a feature

Ask these first, because the answers decide where the code goes:

- Is it Free or Premium? If it is limited, what is the number, and which 402 `code` does it return?
- What does one use cost in Gemini calls and SerpAPI searches?
- Does it store or share new personal data? Then the privacy policy, `PrivacyInfo.xcprivacy` and both stores' privacy forms change too.
- Do app versions already in the stores keep working with the new server? Only add fields and routes; never rename or remove them.

Then build it in this order:

1. **Database** (`backend/migrations/`): add a new numbered file; never edit an applied one. It must also work with the previous server version, so a rollback is safe. Update the row types in `src/db.ts`.
2. **Backend:** the request schema in `src/lib/validation.ts`, the logic in `src/services/`, a thin route in `src/routes/`. Use `requireUser` or `requirePremium`, check ownership, and add `rateLimit` if it costs money. Put limits in `src/services/plan.ts`. Add tests in `test/`, with outside services mocked.
3. **Shared client** (`mobile/shared/`): the DTO in `data/model/Models.kt`, the call in `data/remote/SynapCartApi.kt`, a repository method, and a Swift-friendly function in `shared/SynapCartClient.kt`. Test with `MockEngine` in `SharedTest.kt`. Call the repository directly; add a use case only when it holds real logic.
4. **Text:** Android `values/strings.xml` (Turkish) and `values-en/strings.xml`, then run `iosApp/scripts/generate_resources.py` for iOS.
5. **Android:** a screen and ViewModel in `app/.../ui/screens/<feature>/`, and a route in `ui/navigation/`.
6. **iOS:** a view in `iosApp/SynapCart/Features/<Feature>/`, reusing `Design/Components.swift`.
7. **Website and docs:** plan numbers in `web/lib/site.ts`, legal pages if data use changed, and the `CLAUDE.md` of each repo you touched.

Release the server first, then the apps.

User-facing text is Turkish by default, with English for both apps (the iOS strings are generated from the Android ones) and agent replies in the user's `language`.
