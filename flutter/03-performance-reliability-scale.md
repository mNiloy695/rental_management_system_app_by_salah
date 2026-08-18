# 03 — Performance, Reliability & Scale (10M Users)

Client-side engineering playbook for operating the Flutter app at 10M-user scale:
hard numbers, measurement, observability, and incident response.

---

## 1. Performance Budgets (hard, CI-enforced)

| Metric | Budget | How to measure | CI gate |
|---|---|---|---|
| Cold start → first frame (mid-range Android, Profile) | **< 300 ms** | `flutter run --profile` + `--trace-startup` | fail if p95 > 350 ms |
| App size (arm64 APK split) | **< 25 MB** | `flutter build apk --split-per-abi --release` | fail if > 25 MB |
| App size (AppBundle) | **< 40 MB** (Play limit 150 MB) | `flutter build appbundle` | report |
| Frame time | **60 fps** p95 (jank < 5%) | DevTools timeline / `frameTiming` events in release | manual gate |
| Memory (owner dashboard + charts) | **< 180 MB** peak on 4 GB device | DevTools memory, `flutter test` memory probe | report |
| Screen load bandwidth | **≤ 150 KB** p95 | Network inspector / proxy logs | report |
| Full DB (Drift) size after 1 year of heavy use | **< 120 MB** | staging soak test | report |
| Background sync battery impact | **< 0.5%/day** | WorkManager stats on device farm | report |

### Size levers (in order of payoff)

1. `--split-per-abi` + `android:extractNativeLibs=false` + `shrinkResources` (R8 full mode).
2. Keep dependency count ≤ 30; watch transitive weight (charts lazy-imported).
3. No bundled fonts beyond Inter/Noto Sans Bengali subsets (Arabic/Devnagari glyph subsets
   excluded via `fontSubset` if unused).
4. `deferredComponents` only for reports/PDF if needed — measure first.
5. R2 media is WebP 800×800 — never bundle media; `cached_network_image` with `memCacheWidth`
   matching device density.

### Startup levers

1. Defer FCM/analytics init to post-first-frame (`WidgetsBinding.addPostFrameCallback`).
2. Lazy `Riverpod` providers; no synchronous work in `main()` beyond ProviderScope + app widget.
3. Drift open is async and lazy (first DB touch on first list screen, not at startup).
4. Avoid `FontLoader`/`GoogleFonts` network fetch on cold start (bundle fonts).

---

## 2. Observability

| Signal | Tool | Events |
|---|---|---|
| Crashes / native | Firebase Crashlytics + Sentry (dual until Sentry proven; then Sentry primary) | all crashes, `fatal` severity; source maps uploaded per release |
| Errors (non-fatal) | Sentry | every `Failure` mapped from API envelope, offline sync failures (with reason), token-refresh failures |
| Analytics | Firebase Analytics | screen_view, auth events (login_success/failure_reason), feature usage (invoice_created, payment_recorded, sms_sent, recharge_requested), conversion funnel (register → first property → first invoice) |
| Performance | Firebase Performance (RUM) + Sentry traces | cold_start, screen_load (per route), api_latency (per endpoint bucket), outbox_sync_duration, image_load |
| App health | Play Console Vitals / App Store | ANR, OSR, crash-free sessions, battery drain — reviewed every rollout gate |
| Backend correlation | Sentry `trace_id` ↔ Django logs | `traceparent` header passthrough; correlate outbox failure to backend 5xx |

### Privacy & sampling

- No PII in event names/params (phones are PII — use hashed user_id only).
- Debug traces sampled 1% in prod; analytics consent gate on first run (BD PDPA-friendly).
- Breadcrumbs capped at 20 events per crash; payloads truncated at 1 KB.

### Alerting (on-call runbook triggers)

1. Crash-free < 99.5% on any rollout cohort → **halt rollout**.
2. `login_success` rate drop > 5% vs 7-day baseline → **P1** (auth outage).
3. `api_latency` p95 > 5 s for `owner-dashboard`/`invoices` → **P2** (backend or cache).
4. Outbox failure rate > 10% over 30 min → **P2** (sync stuck; check idempotency + server 429).
5. Cold-start p95 > 350 ms on release cohort → **P2** (perf regression).

---

## 3. Reliability Targets

| Target | Value |
|---|---|
| Crash-free sessions | ≥ 99.5% |
| Offline outbox success within 5 min of connectivity | ≥ 99% |
| Sync conflict (server-wins) rate | < 0.1% of writes |
| Duplicate money op caused by replay | **0** (idempotency-key enforced) |
| Push delivery (FCM ack) | ≥ 95% |
| App Store/Play approval pass on first submission | ≥ 90% (policy checklist maintained) |

### Failure-handling doctrine

- **Fail-open** everywhere on the client: if Drift is corrupt → wipe DB and refetch (never crash);
  if cache read fails → network fetch; if network fails → stale + banner (never blank screen).
- **Graceful degradation order**: live data → cached data → last-known summary → offline screen
  with retry. Every list/detail screen implements all four in its page doc.
- **Kill-switch**: Remote Config `app.enabled=false` shows maintenance screen with support
  contact; `app.force_min_version` forces upgrade (used for breaking API changes).

---

## 4. Scale Playbook — Client Behavior at 10M Users

### 4.1 Request shaping
- **Coalescing**: duplicate in-flight GETs (same url+params) share one Future — dashboard
  prefetch storms collapse to 1 request.
- **Rate limiting (outbox)**: max 30 writes/min global; honor `Retry-After` on 429; exponential
  backoff 15 s → 30 min with jitter, cap 24 h, then surface "sync delayed" banner.
- **Priority classes**: P0 = money writes (payments, recharge, subscription) — expedited
  WorkManager job; P1 = forms; P2 = read-state sync (notifications read, batch 60 s).

### 4.2 Cache stampede protection
- Month-start invoice generation is a natural spike. Dashboard/ledger TTLs randomized ±10%;
  refresh scheduling jittered; no synchronized midnight refresh storm.

### 4.3 Push at scale
- FCM topic per role (`owner_*`, `tenant_*`) only for broadcast announcements; per-user tokens
  for transactional push. Payloads ≤ 2 KB, no PII. Badge via lightweight `unread-count`.

### 4.4 Offline recovery storms
- After an outage, clients reconnect in waves: staggered sync start (±2 min), small batches
  (20), server `Retry-After` respected. Idempotency keys make replays safe — this is the
  backbone guarantee for money ops.

### 4.5 Geo/network realities (BD market)
- 3G is common: gzip via backend (Django GZipMiddleware) + ETag conditional GETs; image
  placeholders (blurhash) while WebP streams in; `connectivity_plus` distinguishes
  wifi/cellular and pauses prefetch on cellular unless user opted in "reduce data".

---

## 5. Capacity Planning (client-side view)

| Item | 1M MAU | 10M MAU |
|---|---|---|
| APK download traffic (25 MB × monthly installs ~2%) | ~0.5 TB/mo | ~5 TB/mo (CDN — Play/App Store serve; cost is theirs) |
| FCM sends | ~1M/mo | ~10M/mo (free tier, fine) |
| R2 media reads (presigned GET) | ~50M/mo | ~500M/mo — must hit CDN edge (R2 public CDN) |
| Drift cache pressure | trivial | per-device bounded by TTL pruning + 120 MB cap |
| API request rate from app | ~10 RPS | ~100 RPS p95 — within Django horizontal scaling plan (read replicas + Redis) |

Client-side scaling is mostly **free** (CDN + device caches); the constraint moves to the
backend — this doc keeps the client on the "polite neighbor" path so backend capacity stays
predictable.