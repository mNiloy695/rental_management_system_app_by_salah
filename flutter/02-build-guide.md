# 02 — BariManage Flutter: End-to-End Build Guide

From `flutter create` to staged production rollout. Everything the team needs to build,
test, release, and operate the lightweight Flutter client.

---

## 1. Bootstrap

```bash
flutter create --org com.barimanage --project-name barimanage_app --platforms android,ios barimanage_app
```

- **SDK constraints**: `environment: { sdk: ">=3.24.0 <4.0.0" }`, Dart 3 (null safety, records,
  patterns).
- **Min/max targets**: Android `minSdk 23`, `targetSdk` latest stable; iOS 14+ (arm64 + x64 slice
  for legacy devices is optional — drop x64 at 5% adoption).
- **Repository**: `barimanage_app/` monorepo root with `melos` (optional; single package is
  preferred to keep build time and tree-shaking optimal — add melos only when web/desktop or a
  second app arrives).
- `flutter analyze` + `dart format` wired into pre-commit; `analysis_options.yaml` from
  `flutter_lints` + `strict` rules (no `any`, `avoid_dynamic_calls`, `require_trailing_commas`).

## 2. Flavors & Environment

| Flavor | Dart-define | API base | Pinning | FCM project | Sentry env |
|---|---|---|---|---|---|
| `dev` | `--dart-define=FLAVOR=dev` | `https://api.barimanage.com/api` (staging) | off | staging | dev |
| `staging` | `--dart-define=FLAVOR=staging` | staging | on | staging | staging |
| `prod` | `--dart-define=FLAVOR=prod` | `https://api.barimanage.com/api` | on | prod | production |

- Flavors via `flutter_flavorizr` or manual `AndroidManifest`/Xcode scheme templates; app name
  suffixed (`BariManage Dev`) in non-prod.
- All secrets injected at CI time via env (never committed, never `--dart-define` in repo).

## 3. Dependency Budget (curated, ~25 packages)

**Keep the APK light: `targetPlatform x64` + `arm64` splits, < 45 MB per split, < 25 MB `arm64`.**

| Area | Packages |
|---|---|
| State | `flutter_riverpod`, `riverpod_annotation` (codegen) |
| Routing | `go_router` |
| **UI/UX (design system)** | **`shadcn_flutter`** (84 components, BSD-3; standalone — see `04-ui-ux-design-system.md`; fallback: `forui`) |
| Network | `dio`, `dio_cache_interceptor` |
| Local DB | `drift`, `sqlite3_flutter_libs` (+ `sqlcipher_flutter_libs` if device-level encryption enabled) |
| Serialization | `freezed_annotation`, `json_annotation`, `build_runner` (dev), `json_serializable` (dev) |
| Secure storage | `flutter_secure_storage` |
| Biometrics | `local_auth` |
| Push | `firebase_core`, `firebase_messaging` |
| Analytics/observability | `firebase_analytics`, `firebase_crashlytics`, `sentry_flutter` |
| i18n | `flutter_localizations`, `intl` (+ `ShadcnLocalizations.delegate` from shadcn_flutter) |
| Forms | `formz` (or `reactive_forms` if complex wizard needs) |
| Connectivity | `connectivity_plus` |
| Background | `workmanager` |
| Images | `cached_network_image` (WebP-aware), `image_picker` |
| Charts | `fl_chart` (lazy-imported — reports only) |
| Utils | `uuid`, `intl_phone_number_input`, `url_launcher`, `package_info_plus`, `device_info_plus` |

**Budget policy**: every new dependency needs a written justification in the PR (size delta,
purpose); CI fails if `flutter build apk` split grows > 250 KB or pub deps > 30 direct.
UI/UX stack is **shadcn_flutter only** — no Material widget kits, no additional animation
libraries (see `04-ui-ux-design-system.md`).

## 4. Module Build Order (milestones)

1. **Foundation** — project, flavors, theme, l10n (en/bn), router shells, error mapper,
   Dio client + auth interceptor, secure storage, Connectivity watcher.
2. **Auth core** — AuthController, OTP API service, login/register/forgot/reset screens,
   biometric lock, session bootstrap (merge gate: login → dashboard works).
3. **Read-only owner core** — owner dashboard, properties list/detail, invoices list/detail
   (merge gate: dashboard → properties → invoices drill-down).
4. **Write paths** — tenants, agreements, payments (merge gate: create tenant → agreement →
   invoice → payment round-trip).
5. **Offline engine** — Drift schema, DAOs, outbox, sync worker, offline banners.
6. **Wallet + subscription** — online-only screens, gateway callback, SMS reminder modal.
7. **Utility bills + maintenance + announcements + reports** (owner).
8. **Tenant portal** — tenant dashboard, invoices/pay, utility proof submission, maintenance
   requests, notifications.
9. **To-let marketplace** — public listing browse/search/detail/contact, owner listings.
10. **Push + deep links + observability hardening.**

## 5. Codegen & Quality Gates

```bash
dart run build_runner build --delete-conflicting-outputs   # freezed, json, riverpod
flutter gen-l10n                                          # ARB → Dart
flutter analyze && dart format --set-exit-if-changed .
```

CI gate: `analyze` clean, `format` clean, all tests green, dependency-budget check, APK split
size report, `flutter test --coverage` with ≥ 70% line coverage on `core/` + `features/*/domain`.

## 6. Testing Strategy

| Level | Tooling | Coverage target | What |
|---|---|---|---|
| Unit | `flutter_test` + `mocktail` | domain 100%, data 90% | use cases, DTO parsing (fixtures from real API responses), outbox replay logic, error mapper, BDT/BN formatting |
| Widget | `flutter_test` + `riverpod_test` | 60% of screens | state matrix per page doc (loading/empty/error/success/offline), form validation |
| Golden | `golden_toolkit` | critical screens (login, invoice, dashboard) | EN + BN, light + dark, small + large text |
| Integration | `integration_test` | 1 per critical flow | login→dashboard, invoice→payment round-trip (against staging API, seeded data), offline→online outbox replay |
| E2E smoke | Patrol (optional) | release candidates | real device matrix: Android 8/12/14, iPhone SE/13/15, 3G throttled |

Fixtures: a `test/fixtures/` folder with JSON snapshots captured from the real staging API;
goldens checked into repo with explicit `-update-goldens` PR process.

## 7. CI/CD (GitHub Actions + Fastlane + Codemagic optional)

```mermaid
flowchart LR
    PUSH["push / PR"] --> CI["CI: analyze + format + unit/widget/golden\n+ dependency budget + APK size report"]
    CI -->|"main merge"| TAG["tag vX.Y.Z (semver)"]
    TAG --> BUILD["build: flutter build apk --flavor prod\n+ appbundle + ipa (fastlane)"]
    BUILD --> UPLOAD["Upload: Play Console (internal) / TestFlight"]
    UPLOAD --> AUTO["Automated smoke (integration_test on cloud devices)"]
    AUTO -->|"pass"| STAKE["Staged rollout\n1% → 10% → 50% → 100% (48h gates)"]
    STAKE -->|"crash-free < 99.5% or ANR spike"| ROLLBACK["Halt + rollback via Play Console / remote config kill-switch"]
```

- `fastlane` lanes: `beta` (Play internal / TestFlight), `prod` (Promote). Code signing:
  Android — Play App Signing (upload key in CI secrets); iOS — App Store Connect API key +
  match.
- Versioning: `version: X.Y.Z+N` bumped by CI from tag; `build_number` = CI run id.
- Changelog: `CHANGELOG.md` maintained per release; user-visible changes localized EN/BN.
- **Rollout gates**: 48 h at 1% with crash-free ≥ 99.5% and no auth/login error spike; then
  10%, 50%, 100%. Kill-switch = Firebase Remote Config `app.force_min_version` (blocks old
  clients with upgrade dialog) + `app.enabled` (false → graceful maintenance screen).

## 8. Feature Flags & Remote Config

| Key | Owner | Default | Purpose |
|---|---|---|---|
| `app.enabled` | Ops | true | global kill-switch |
| `app.force_min_version` | Ops | — | force-upgrade floor |
| `sync.batch_size` | Platform | 20 | outbox batch tuning |
| `sync.interval_min` | Platform | 15 | background prefetch |
| `wallet.available` | Product | true | wallet feature gate |
| `to_let.available` | Product | true | marketplace gate |
| `report.new_charts` | Product | false | progressive rollout of charts |

Flags fetched on bootstrap (background, non-blocking, 1 h TTL) and on every cold start.

## 9. Release Checklist (per version)

1. Changelog EN/BN updated; version bumped (CI).
2. Full CI green incl. goldens; integration smoke passed on staging.
3. App Store / Play listing assets updated (screenshots EN/BN, store description).
4. Sentry release + Firebase app version tagged at build.
5. Staged rollout per §7; watch: crash-free %, login success rate, outbox failure rate,
   cold-start p95, ANR/OSR.
6. Post-100%: archive config, mark rollout complete, notify support (WhatsApp/support email)
   with known issues.