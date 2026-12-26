# SynapCart roadmap

What has been built, why it is built this way, and notes for working on it in a cloud session. What is left before publishing is in [LAUNCH.md](LAUNCH.md). How the code works is in each repo's `CLAUDE.md`. The detailed plan for each phase is in this file's git history.

## Status

| Phase | Repo | State |
|---|---|---|
| 1. Backend hardening | backend | Done, then replaced by phase 8 |
| 2. Premium: quota, billing, price alerts, compare | backend | Done, ported in phase 8 |
| 3. Android release readiness | mobile | Done |
| 4. Android design system, Turkish and English | mobile | Done |
| 5. Android Premium: Play Billing, paywall, FCM, compare | mobile | Done in code; never tested against Play |
| 6. Website: landing, legal, support, account deletion | web | Done; placeholders left |
| 7. Umbrella docs | synapcart | Done |
| 8. Cloudflare: Hono Worker on D1, OpenNext | backend, web | Staging is live; production is not deployed |
| 9. iOS app and App Store billing | all | Builds and passes its unit tests; never tested on TestFlight |
| 10. Launch | all | [LAUNCH.md](LAUNCH.md) |

## Decisions by the owner

- **Business model:** free with an optional Premium subscription, sold by the App Store and Google Play.
- **Premium features:** more results with deeper analysis, price-drop alerts, product comparison, unlimited history.
- **Design:** dark only. **Languages:** Turkish and English.
- **Order:** iOS first, then Android.
- **Data:** D1 started empty. Nothing was migrated from the old Render database.

## Session setup notes (cloud containers)

- **Android SDK** is not preinstalled. Use cmdline-tools **14742923** (v19) or older. Newer ones write SDK XML v4, which AGP 9.1 can't read ("Cannot invoke List.get… path is null").
  ```bash
  mkdir -p /opt/android-sdk/cmdline-tools && cd /tmp
  curl -sSL -o clt.zip https://dl.google.com/android/repository/commandlinetools-linux-13114758_latest.zip
  unzip -q clt.zip -d /opt/android-sdk/cmdline-tools && mv /opt/android-sdk/cmdline-tools/cmdline-tools /opt/android-sdk/cmdline-tools/latest
  export ANDROID_HOME=/opt/android-sdk
  yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses
  $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platforms;android-36.1" "build-tools;36.0.0" "platform-tools"
  echo "sdk.dir=/opt/android-sdk" > local.properties   # in the synapcart_mobile root; gitignored
  ```
- **Maven Central rate-limits** the proxy with HTTP 429. Use Google's mirror through a local init script, and never commit it. Gradle treats a 429 as fatal instead of trying the next repository, so the script also points every `repo.maven.apache.org` repository (including the plugin portal's redirect target) at the mirror:
  ```bash
  mkdir -p ~/.gradle/init.d && cat > ~/.gradle/init.d/mirror.gradle.kts <<'EOT'
  val mirror = "https://maven-central.storage-download.googleapis.com/maven2/"
  fun RepositoryHandler.redirectCentral() {
      all {
          if (this is MavenArtifactRepository && url.host == "repo.maven.apache.org") url = uri(mirror)
      }
  }
  beforeSettings {
      pluginManagement.repositories { maven(mirror); redirectCentral() }
      dependencyResolutionManagement.repositories { maven(mirror); redirectCentral() }
  }
  EOT
  ```
  Then run `./gradlew --no-daemon :app:compileDebugKotlin :app:testDebugUnitTest :app:lintDebug :app:assembleRelease`.
- **Backend:** `npm install` (`.npmrc` sets legacy-peer-deps), then `npm test` and `npm run typecheck`. To run locally, copy `.dev.vars.example` to `.dev.vars`, then run `npm run db:migrate:local && npm run dev -- --port 8001 --inspector-port 9230`. The agent endpoints need real Gemini and SerpAPI keys; everything else works with dummy keys. Local emails are written to `.wrangler/tmp/email/`.
- **Running two `wrangler dev` servers at once** (backend and web preview) needs distinct `--inspector-port`s. The web Worker's `global_fetch_strictly_public` flag blocks its `/api` rewrite from reaching `localhost`, so drop it in a throwaway local config when testing end to end.
- **Mobile ↔ backend contract check:** the shared module's `SynapCartApi` is the only client. Point a temporary `commonTest` at `http://localhost:8001/` with a real engine, or use the Ktor `MockEngine` tests in `shared/src/commonTest`.
- **Kotlin/Native:** `:shared:compileKotlinIos*` works on Linux, but linking frameworks and running iOS tests needs macOS; CI uses `macos-26`. Shared-module libraries must be built with Kotlin ≤ 2.3, the project's Kotlin version (klib ABI).
- **Web** needs `npm install`, then `npm run lint && npm run build`. Use the preinstalled Playwright and Chromium for screenshots.
- **Conventions:** user-facing text is Turkish (EN added in Phase 4). Commit messages are in English. Don't open PRs unless asked.
