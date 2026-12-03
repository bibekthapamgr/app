# ProxyFlow for Android

ProxyFlow is a free, original Android app that routes your apps' TCP traffic through your own proxy — HTTP CONNECT or SOCKS5, optionally over TLS — using Android's `VpnService`. It needs no account and has no backend.

What it promises, and where that ends (the single source for these claims is `docs/m6/routing-and-limitations.md`, which supersedes the device rows of `docs/m1/02-traffic-support-matrix.md`):

- **While connected**, if the proxy stops working, traffic is blocked instead of being sent around the proxy. Site names are resolved by the proxy, not looked up by the phone; an app's own encrypted DNS (or Android's Private DNS set to a provider) goes through the proxy too, which then sees addresses instead of names.
- **Not carried:** UDP (QUIC, calls, games — refused so apps fall back to TCP), ping and other ICMP, and devices on the local network (printers, casting). IPv6 destinations work only if the proxy has IPv6.
- **Outside the VPN:** ProxyFlow's own connection to the proxy (by design) and, by Android's rules, some of Android's own traffic and that of privileged preinstalled apps (on Android 15, Google Play services opened connections around the VPN), apps in a work profile, Private space or another user, and tethered devices.
- **When ProxyFlow is not connected** — before it starts, after the user disconnects, or when Android removes the VPN (another VPN app takes over, or ProxyFlow's process ends) — apps use the normal network, unless Android's Always-on VPN with "Block connections without VPN" is turned on. Only the user can turn that on, in Android's VPN settings; the app shows what Android last said about it and guides the user there (Settings › System kill switch), and never claims an app toggle can do it.

**Status**

- **M1 — requirements, feasibility, UI/UX:** delivered (`docs/m1/M1-acceptance-report.md`). The owner chose minSdk 29 (D3).
- **M2 — Android foundation:** delivered and merged (`docs/m2/M2-acceptance-report.md`).
- **M3 — proxy profiles and secure storage:** delivered and merged (`docs/m3/M3-acceptance-report.md`). Profiles are stored in Room; usernames and passwords are encrypted under an Android Keystore key made for each set of credentials (ADR-0006, ADR-0009).
- **M4 — HTTP CONNECT, SOCKS5 and the engine:** delivered and merged (`docs/m4/M4-acceptance-report.md`). The Go packet engine (`engine/`) carries TCP through SOCKS5 and HTTP CONNECT proxies, optionally over TLS checked by Android's trust manager.
- **M5 — Android VpnService integration:** delivered and merged (`docs/m5/M5-acceptance-report.md`, `docs/m5/vpn-service-integration.md`, ADR-0010). Connect asks for Android's VPN consent behind an explainer, checks the proxy before anything changes on the phone (a proxy that refuses the check never shows Connected), then runs the engine on the VPN interface and says Connected once Android routes apps into it; apps' TCP goes through the proxy, and once connected a failure holds traffic instead of sending it around the proxy. Proven on emulators against real proxies with packet captures. "Test connection" in the profile form still says testing isn't available (decision D6).
- **M6 — DNS, TLS and traffic routing:** delivered and merged (`docs/m6/M6-acceptance-report.md`, `docs/m6/routing-and-limitations.md`, `docs/m6/packet-capture-report.md`, ADR-0011). Apps' names are answered on the phone with placeholder addresses and reach the proxy as names, which the proxy resolves; TLS to the proxy is checked by Android's trust manager; UDP and ping are refused; IPv6 destinations work when the proxy has IPv6. Verified on emulators with packet captures.
- **M7 — logs, statistics and reconnect:** delivered and merged (`docs/m7/M7-acceptance-report.md`, `docs/m7/logs-stats-reconnect.md`, ADR-0012). A diagnostic log on the phone (stages, catalogue codes and sanitized details; at most 24 hours and 5,000 entries; Clear leaves nothing readable) with filters, search and a sanitized export; the session's time and approximate traffic; and reconnecting on its own, bounded and cancellable, when the proxy or the phone's network goes away, with traffic held at the VPN interface meanwhile.
- **M8 — kill switch and security hardening:** delivered and merged (`docs/m8/M8-acceptance-report.md`, `docs/m8/security-review.md`, `docs/m8/failure-injection.md`, `docs/m8/mitigation-checklist.md`, ADR-0013). Android's system kill switch explained and its status shown as Android last reported it, with a guide to Android's VPN settings; an Always-on VPN start holds traffic before the proxy is checked; a connection whose process ended is found, logged and explained on the next start; a SOCKS5 proxy that leaves connection requests unanswered makes ProxyFlow reconnect; crash reports sanitized; taps through other apps' windows refused on Disconnect and destructive actions; an explicit network security config; every release library checked against OSV; the engine's bounds tested under load and malformed packets. Process death, with and without Android's kill switch, and a crash were injected on emulators and checked with the lab's witness, packet captures and Android's crash report.

- **M9 — UI integration and feature completion:** delivered, in review as pull request #8 (`docs/m9/M9-acceptance-report.md`, `docs/m9/ui-integration.md`, ADR-0014). Every screen of the design, the connection test, several profiles and switching, the Quick Settings tile, the help and the privacy policy in the app, the open-source notices; 123 screenshots with accessibility checks.
- **M10 — QA, performance and compatibility:** delivered, pull request #9 stacked on #8 (`docs/m10/M10-acceptance-report.md`, `docs/m10/qa-report.md`, `docs/m10/performance-baseline.md`, `docs/m10/compatibility-matrix.md`, ADR-0015). Every Android version from 10 to 16 runs the whole suite in CI with packet captures; the performance bars measured; the owner's phone checklist.
- **M11 — Google Play Console and release:** delivered, pull request #10 stacked on #9 (`docs/m11/M11-acceptance-report.md`, `docs/m11/signing.md`, `docs/m11/store-listing.md`, `docs/m11/declarations.md`, `docs/m11/release-checklist.md`, ADR-0016). The upload key outside the repository, a release workflow that signs, verifies and proves the bundle on clean emulators through the app's own screens, the listing checked like the app's strings, the privacy policy page, every declaration from what the app does; submission waits on the owner's checklist.
- **M12 — launch and maintenance:** delivered, pull request #11 stacked on #10 (`docs/m12/M12-acceptance-report.md`, `docs/m12/maintenance-runbook.md`, `SECURITY.md`, `CHANGELOG.md`, `docs/m12/release-history.md`, ADR-0017). The support process that tells users never to send a proxy password, a named owner and a clock for security reports, the data behaviour locked until the policy review, dependabot and a monthly maintenance issue, the target API watched, a release refused until its changelog and history exist, staged rollouts and the rollback procedure.

**Known issue:** none. (The incident-response runbook's notice goes here when there is one: `docs/m12/incident-response.md` §3.)

## Repository

| Path | Contents |
|---|---|
| `app/` | Application shell: `MainActivity`, navigation graph, bottom bar, manual DI (`AppContainer`), app-level tests and reference screenshots (`app/screenshots/`); `src/androidTest/` holds the VPN's end-to-end tests (real service, engine and proxies on emulators) |
| `core/model/` | Pure Kotlin: proxy profile model and form validation (no Android dependency) |
| `core/designsystem/` | Theme generated from the design tokens, icons, and the reusable components (buttons, cards, fields, dialogs, loading, empty and error states, banners, status pill) |
| `core/data/` | Repositories: profiles in Room (`db/`) with credentials sealed by per-profile Android Keystore keys (`crypto/`), settings and the active profile in DataStore, the diagnostic log in its own Room database (`db/LogDatabase.kt`, `LogRepository.kt`, M7), the `ConnectionController` interface the screens use, and a connection tester that cannot test yet. `src/androidTest/` runs on emulators (Android Keystore) |
| `core/data/schemas/` | Exported Room schema for every database version (checked in CI, used by the migration tests) |
| `core/engine/` | The packet engine for Android: unpacks `engine/build/pfengine.aar` and wraps it (`ProxyEngine`, `EngineSecret`, `AndroidEnginePlatform` with the platform trust manager). `src/androidTest/` runs the real engine on emulators against mock proxies |
| `core/vpn/` | The VPN layer (ADR-0010, ADR-0012): `ProxyFlowVpnService`, `VpnSession` (the connection state machine, reconnecting on its own since M7), `RetryPolicy`, `NetworkMonitor`, `DiagnosticsRecorder` (the session's diagnostic log), `VpnRuntime` and the app's `ConnectionController`, the connection notifications, the lifecycle log (tag `ProxyFlowVpn`). JVM tests drive the session with fakes |
| `engine/` | The packet engine in Go (gVisor netstack, SOCKS5 / HTTP CONNECT / TLS adapters, fake-IP DNS, the gomobile API) and `build-aar.sh`; see `engine/README.md` |
| `core/testing/` | Test fakes (in-memory profile store, software keys standing in for the Keystore on the JVM, a fake connection tester) and the main-dispatcher rule |
| `feature/{home,profiles,settings,logs,about}/` | One module per area: stateless screens, ViewModels, navigation entry points, tests |
| `config/lint/` | Android Lint configuration |
| `lint-rules/` | ProxyFlow's own Lint checks: `LogSecret` (M7), no credential, server, destination, payload, profile or exception message in a logcat statement; `ExceptionSecret` (M8), none in the message of an exception ProxyFlow creates; applied by `:app:lintDebug` |
| `store/` | The Google Play listing's assets, made by `scripts/release/store_assets.py` from the app's own icon and screenshots (M11) |
| `docs/m12/` | The maintenance runbook, triage, incident response, rollback, the policy review, the QA process, the release history (M12); `CHANGELOG.md` and `SECURITY.md` at the root |
| `gradle/libs.versions.toml` | Every dependency and plugin version |
| `scripts/` | `check-secrets.sh` (keys, signing files and credentials in the files or anywhere in the history; rules in `check_secrets.py`), `check_release_manifest.py` (permissions, backups, the network security config, the VPN service and exported components of the release build, and the `@xml` files its APK ships), `osv_scan.py` (the release build's libraries against OSV, with `osv_allowlist.json`, M8), `ci_error_digest.py` and `ci_build_facts.py` (CI summaries), and the end-to-end lab (M5–M8): `e2e_env.sh` (proxies, TLS fronts, DNS servers, destinations, sinks, a gate that breaks the proxy while connected and a bulk server for transfers of known size on the CI runner), `e2e_pki.py` (the run's test CA and certificates), `e2e_servers.py`, `e2e_lab_check.py` (the lab checked from the runner), `e2e_device.sh` (inside the emulator job), `m8_failure_injection.sh` (process death and a crash on the emulator, M8), `m5_evidence.py` to `m8_evidence.py` (logs, packet captures and crash reports checked); M10's `m10_scenarios.sh` and `m10_performance.py`; M11's `release/` (the upload key, the store assets, the privacy page, the UI driver of the signed-bundle smoke, `redact_report.py`, `bump_version.py`, `check_release_ready.py`), `m11_signed_smoke.sh`, `check_listing_claims.py`; M12's `check_data_behavior.py` and `check_target_api.py`; their tests under `tests/` |
| `docs/m1/` … `docs/m11/` | Milestone deliverables and acceptance reports (`docs/m12/` above) |
| `docs/adr/` | Architecture decision records 0001–0017 |
| `design/` | Screen boards, design tokens, contrast checker, Compose colour generator |
| `spike/` | M1 feasibility spike (Go engine prototype, lab harness, evidence runs) |
| `.github/workflows/` | `android.yml` (app checks, builds, the emulator matrix), `engine.yml` (the Go engine AAR, reusable), `release.yml` (the signed bundle and its smoke, M11), `pages.yml` (the privacy page and the M12 document checks, on every push), `secrets.yml` (secrets scan on every push and pull request), `maintenance.yml` (the monthly review issue, M12), `spike.yml` (M1 spike); `dependabot.yml` beside them |

## Environment

| Tool | Version |
|---|---|
| JDK | 17 or newer (CI and the M2 build use 21). Android Studio's bundled JDK works |
| Android SDK | Platform 36 (`platforms;android-36`), current build tools, platform tools |
| Android Studio | A release that supports the Android Gradle Plugin version in `gradle/libs.versions.toml` |
| Gradle | Use the wrapper (`./gradlew`); it downloads the pinned Gradle version |
| Python 3 | For the design-token tools (`design/tools/`) and the checks in `scripts/` |
| Go | 1.27.4, for `engine/` (tests need nothing else; `engine/build-aar.sh` also needs the Android SDK and installs the pinned NDK) |

Point the build at your SDK with `ANDROID_HOME` or a `local.properties` file containing `sdk.dir=/path/to/Android/sdk` (Android Studio writes it; it is git-ignored).

## Build and test

```bash
(cd engine && go test -race ./...)      # the Go engine: adapters, mock proxies, netstack, lifecycle, leaks
engine/build-aar.sh                     # engine/build/pfengine.aar, needed by :core:engine (Go, JDK, Android SDK)
./gradlew :app:assembleDebug            # debug APK: app/build/outputs/apk/debug/
./gradlew testDebugUnitTest :core:model:test :lint-rules:test  # all JVM, ViewModel and Robolectric UI tests, and the Lint check's
./gradlew :core:data:connectedDebugAndroidTest  # Keystore and storage tests on a connected phone or emulator
./gradlew :core:engine:connectedDebugAndroidTest  # the engine on a phone or emulator (needs the AAR)
./gradlew :app:connectedDebugAndroidTest   # the VPN end to end; needs the proxies (docs/m5/vpn-service-integration.md §5)
./gradlew spotlessCheck                 # Kotlin formatting (ktlint); spotlessApply fixes it
./gradlew :app:lintDebug                # Android Lint for the app and every module it uses
./gradlew :app:assembleRelease          # R8-shrunk release APK (unsigned without signing config)
./gradlew :app:verifyRoborazziDebug     # compare every screen with its copy in app/screenshots/
./gradlew :app:recordRoborazziDebug     # re-record app/screenshots/ after a UI change you meant
python3 scripts/check_release_manifest.py  # after assembleRelease: permissions, backups, trust, exports
./gradlew -q :app:dependencies --configuration releaseRuntimeClasspath > deps.txt && python3 scripts/osv_scan.py deps.txt  # known vulnerabilities
scripts/check-secrets.sh                # files you would commit; --history scans every commit
```

`scripts/check-secrets.sh` also works as a pre-commit hook: `ln -s ../../scripts/check-secrets.sh .git/hooks/pre-commit`.

The same checks run in CI (`.github/workflows/android.yml`). Most tests run on the JVM with Robolectric. What needs Android itself runs on emulators in CI (every level from API 29 to 36 since M10): the Android Keystore (`core/data`), the engine (`core/engine`), and since M5 the VPN end to end (`app/src/androidTest`), against real proxies on the runner, with the emulator's uplink captured and checked afterwards (`scripts/m5_evidence.py`; since M6 also DNS, TLS to the proxy, IPv6, UDP and ping, `scripts/m6_evidence.py`; since M7 the traffic counters against controlled transfers, reconnections and the diagnostic log, `scripts/m7_evidence.py`; since M8 process death with and without Android's kill switch and a crash with a planted secret, `scripts/m8_failure_injection.sh` and `scripts/m8_evidence.py`).

After changing a Room entity, build `core/data` (any of the commands above) and commit the regenerated file in `core/data/schemas/` together with a migration and its test (ADR-0009).

What CI adds for reviewers:

- Every Gradle step runs even when an earlier one failed, so one run reports every problem; none runs unless the Gradle wrapper passed validation. On failure, `scripts/ci_error_digest.py` collects compiler errors, ktlint findings, failed tests (with a description of the screen for UI tests) and Lint issues into annotations, readable on the run page and through the GitHub API even where logs can't be downloaded.
- `scripts/ci_build_facts.py` reports test counts per module, APK sizes, the permissions of the merged manifests and the shipped libraries as notices.
- The release build's merged manifest must pass `scripts/check_release_manifest.py`: only allow-listed permissions (none but androidx.core's own receiver permission in M2), backups and device transfers off, not debuggable, no cleartext opt-in, a network security config with no cleartext and the system's certificate authorities only (M8), nothing exported without a permission except the launcher activity; and what the release APK ships for that config and both backup rule files, read back with aapt2, must pass the same checks in every configuration it ships (M8), since a library's qualified variant would apply where it matches and the release build type's own copy instead of main's.
- Every library the release build ships is checked against OSV at its resolved version (`scripts/osv_scan.py`, M8): an advisory rated HIGH or CRITICAL, or unrated, fails the run unless `scripts/osv_allowlist.json` gives the reason it can't reach ProxyFlow and a date to look again.
- Every screen is compared with its committed image (`verifyAndRecordRoborazziDebug`); a changed screen fails the run and its new image is recorded. On pull requests a separate job publishes the images on the branch `ci-screenshots/<branch>`, also after a failed run; copy them into `app/screenshots/` when the change is meant. That job is the only one with a token that can push, and it never pushes to the pull request itself.
- The Room schema generated from the entities must equal the committed one in `core/data/schemas/`; the generated file is published with the screenshots (`ci-screenshots/<branch>`).
- The `engine` job checks the Go modules against the checksum database (it rebuilds `go.sum` from nothing and compares), runs gofmt, vet, the engine tests with the race detector and a 30-second fuzz run of every parser and (since M8) the packet loop, and builds the AAR — only from verified modules, after govulncheck passed over the engine and gomobile's runtime package — reporting its size, hashes, page alignment, linked modules and the govulncheck verdict. The `build` and `device` jobs use that AAR.
- The `device` job runs the instrumented tests on Android emulators (every level from API 29, the minimum, to 36) — the real Android Keystore, the real engine against mock proxies, the VPN end to end against real proxies with the uplink captured, and since M8 the failure injection — and reports every test and its result as a notice.
- `secrets.yml` runs the secrets scan on every push and pull request, whatever changed, over the current files and every commit; findings name the file and line, never the value.
- Each run's **android-reports** artifact holds the APKs, test and Lint reports, screenshots and, for changed screens, Roborazzi's comparison images.

### Application ID

The application ID is provisional: `app.proxyflow.android` (debug builds add `.debug`). Change it before the first Play upload in `gradle.properties` (`proxyflow.applicationId`) or per build with `-Pproxyflow.applicationId=com.example.proxyflow`. The Kotlin package (`app.proxyflow`) does not need to change with it.

### Release signing

Signing keys and passwords are never committed. To sign release builds locally, copy `keystore.properties.example` to `keystore.properties` (git-ignored) and fill it in, or set `PROXYFLOW_KEYSTORE_FILE`, `PROXYFLOW_KEYSTORE_PASSWORD`, `PROXYFLOW_KEY_ALIAS` and `PROXYFLOW_KEY_PASSWORD` (CI secrets). Without them, `assembleRelease` produces an unsigned APK. Keep the keystore outside the repository.

### Design tokens

`design/tokens/proxyflow.tokens.json` is the source of truth for colours. After changing it:

```bash
python3 design/tools/check_contrast.py          # WCAG 2.2 AA check of every required pair
python3 design/tools/generate_compose_colors.py # rewrites core/designsystem/.../theme/Color.kt
```

`TokenColorsTest` fails if `Color.kt` and the tokens disagree.

## Run the M1 spike

```bash
cd spike
sudo -E HEV_TAG=2.19.3 FUZZTIME=30s GO_TEST_REPEAT=20 ./run_spike.sh   # Linux + root; package list in spike/README.md
```

## Licence

Apache License 2.0 (`LICENSE`) — the product owner's decision D8, 2026-11-14. Third-party components and their licences: `docs/m1/08-dependency-review.md` (spike) and `docs/m2/` (app dependencies).
