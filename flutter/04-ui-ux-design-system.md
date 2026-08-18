# 04 — UI/UX Design System (GitHub-Sourced Stack)

The UI/UX skill stack chosen for the Flutter app, sourced from open-source GitHub projects,
mapped 1:1 to the existing web design system (`DESIGN.md` + shadcn/base-ui "base-nova" palette).

---

## 1. Selection — Best GitHub UI/UX Libraries for Flutter

Evaluation date: 2026-08. Weighted for a **lightweight, 10M-user, BD-market app** with
**design-language parity to the existing Next.js frontend**.

| Library | GitHub | ★ | License | Components | Material-free | GoRouter | Verdict |
|---|---|---|---|---|---|---|---|
| **shadcn_flutter** | [sunarya-thito/shadcn_flutter](https://github.com/sunarya-thito/shadcn_flutter) | 855 | BSD-3-Clause | **84** | ✅ standalone | ✅ (dedicated docs) | **Primary choice** |
| Forui | [duobaseio/forui](https://github.com/duobaseio/forui) | 2 234 | MIT | 40+ | ❌ (on Flutter primitives) | ✅ | Strong fallback |
| flutter-shadcn-ui | [nank1ro/flutter-shadcn-ui](https://github.com/nank1ro/flutter-shadcn-ui) | ~1k | MIT | shadcn default style | ✅ | ✅ | Alternative (default style) |
| Syzygy UI | [Syzygy-Hub/syzygy-ui-flutter](https://github.com/Syzygy-Hub/syzygy-ui-flutter) | new | MIT | 79 | ✅ zero-dep | ✅ | Too immature |

### Why shadcn_flutter wins
1. **Design parity**: the existing web app (`rental_management_frontend`) is built on
   shadcn/ui + Base UI with the `base-nova` palette (primary `#0B5A3E`, gold `#B8944F`,
   charcoal/off-white tokens). Using shadcn_flutter keeps **one design language across web + iOS + Android**.
2. **Lightweight**: standalone ecosystem — no Material/Cupertino widget dependency →
   smaller binary, faster startup (core requirement, §03 budget < 25 MB arm64).
3. **Active maintenance**: v0.0.51 (Feb 2026), 30 contributors, density system,
   `ShadcnLocalizations` (i18n), theme tokens + New York style.
4. **Tooling fit**: first-class GoRouter support, works inside `MaterialApp` for incremental
   adoption, `ShadcnPreview` for widget development.

### Fallback policy
- **Forui** if shadcn_flutter stops being maintained or its API churn (0.x) blocks us —
  Forui's token architecture (theme CLI, MIT) makes migration mechanical. Do NOT adopt both.
- **flutter-shadcn-ui** only if the product decides on shadcn "default" style instead of New York.

---

## 2. Design Tokens (mirror of web `DESIGN_SYSTEM.md`)

| Token | Web value | shadcn_flutter mapping |
|---|---|---|
| Primary | `#0B5A3E` (green, light+dark) | `colorScheme.primary` |
| Brand accent | `#B8944F` light / `#C9A96E` dark (warm gold) | `colorScheme.secondary` |
| Background | `#FAF9F6` light / `#121212` dark | `colorScheme.background` |
| Surface/card | off-white `#FFFFFF` / `#1C1917` | `colorScheme.card` |
| Text primary | `#1C1917` light / `#F5F5F5` dark | `colorScheme.foreground` |
| Text muted | web `text-secondary`/`text-caption` | `colorScheme.mutedForeground` |
| Border | `black/5`, `white/10` | `colorScheme.border` |
| Success / warning / danger / info / draft | semantic tokens | `colorScheme.success` / `warning` / `destructive` / `info` / `draft` (extensions) |
| Radius | `12px` (`--radius-lg`) | `theme.radius` (shadcn radius scale) |
| Shadow | layered (ambient + tight overlay) | shadcn `elevation` tokens |
| Typography | Inter + Noto Sans Bengali | Inter (latin) + Noto Sans Bengali (bn) font families |

Theme code sketch:

```dart
ShadcnApp(
  title: 'BariManage',
  home: const AppShell(),
  theme: ThemeData(
    colorScheme: ColorScheme(
      primary: const Color(0xFF0B5A3E),
      secondary: const Color(0xFFB8944F),
      background: const Color(0xFFFAF9F6),
      card: const Color(0xFFFFFFFF),
      foreground: const Color(0xFF1C1917),
      mutedForeground: ...,
      border: ...,
      destructive: ...,
      // base-nova semantic tokens (light)
    ),
    darkColorScheme: ColorScheme(
      primary: const Color(0xFF0B5A3E),
      secondary: const Color(0xFFC9A96E),
      background: const Color(0xFF121212),
      card: const Color(0xFF1C1917),
      foreground: const Color(0xFFF5F5F5),
      // dark variants
    ),
    radius: 0.75, // ~12px on the shadcn scale
    density: Density.comfortable,
  ),
  localizationsDelegates: [ShadcnLocalizations.delegate, ...],
  locale: localeProvider, // from app i18n (en/bn)
)
```

**Theme rules**
- Tokens live in one file (`app/theme/tokens.dart`); components never hard-code colors.
- Light/dark follow system with in-app override persisted (matches web `localStorage.theme`).
- Bengali glyphs: Noto Sans Bengali loaded for the `bn` locale only (bundled subset, not
  network — startup budget).
- `Density.comfortable` default (48dp touch targets), `compact` on tablets/sidebar.

---

## 3. Component Map — Web (Next.js/shadcn) → shadcn_flutter

| Web component (existing) | shadcn_flutter component | Notes |
|---|---|---|
| Sidebar (collapsible, categories) | `Sidebar` / `NavigationRail` interop | web parity; mobile → `BottomNavigationBar` (≤5) |
| Topbar (breadcrumbs, profile, bell) | `Header` + `Breadcrumbs` + `NavigationMenu` | |
| StatCard / KpiStatCard | `Card` + custom `StatCard` wrapper (tokens) | keep fluid typography pattern |
| Table (sticky header, hover) | `Table` (density-aware, paint-order) | |
| Badge / StatusBadge | `Badge` | status colors from semantic tokens |
| Button (cva variants) | `Button` (primary/secondary/destructive/ghost/icon) | |
| Input / InputGroup / Textarea | `Input`, `TextArea`, `InputFeature` | phone field: `intl_phone_number_input` inside Input |
| Dialog / ConfirmDeleteDialog | `Dialog` / `ConfirmDialog` pattern | |
| Sheet (mobile nav) | `Sheet` | |
| DropdownMenu / Command (search) | `DropdownMenu`, `Command`-equivalent (`Popover` + list) | |
| PaginationControls | `Pagination` (custom pagination-controls) | DRF page-number driven |
| Skeleton | `Skeleton` (shimmer) | loading states per page docs |
| SearchInput | `Input` + `SearchIcon` feature (debounced) | |
| Toaster (react-hot-toast) | `Toast` / `ToastView` | error/success toasts per page docs |
| Tabs / SegmentedControl | `Tabs` / `SegmentedControl` | invoices status filter, properties view switcher |
| Currency formatter | `CurrencyInput`-style + `intl` BDT | "Taka in words" for receipts |
| LanguageSwitcher | custom (persist locale, `ShadcnLocalizations`) | |
| Avatar | `Avatar` | R2 presigned GET |
| Charts (reports) | `fl_chart` (lazy import) — not shadcn | keep size budget |
| Empty states | `EmptyStateView`-pattern (custom) | per page docs |

---

## 4. Usage Rules (lightweight budget)

1. **Prefer shadcn_flutter everywhere**; use `Material` widgets only where platform behavior
   matters (text-field keyboard, date picker) — via explicit `MaterialApp` interop, never
   mixing both design languages in one screen.
2. One component per concern: no forking `Button`/`Badge`; extend only via tokens.
3. Lazy-load only `fl_chart` (reports) — everything else is static imports to preserve tree-shaking.
4. Every new component added to `app/theme/` must be **token-driven**; PR gate: no hex colors
   outside `tokens.dart`.
5. Golden tests: login, invoice detail, dashboard (EN+BN, light+dark) — goldens freeze the
   design system per §02.
6. Accessibility: `Density.comfortable` (48dp), contrast ≥ 4.5:1, semantics labels, dynamic type.
7. Do not add animation libs; shadcn_flutter provides motion primitives (fade-through,
   slide, modal transitions) — matches web micro-animations.

---

## 5. Adoption Plan (incremental, matches build milestones §02-4)

1. **Milestone 1 (Foundation)**: theme tokens file + `ShadcnApp` + light/dark + BN fonts.
2. **Milestone 2 (Auth)**: Input, Button, Badge, Toast — login/register/OTP screens.
3. **Milestone 3–4 (Owner core)**: Card, Table, Dialog, Tabs, Pagination — dashboard,
   properties, invoices.
4. **Milestone 5+**: Sheet (mobile nav), Avatar, skeleton polish, EmptyState.
5. **Reports (M9)**: `fl_chart` lazy import inside Card-based chart widgets.

Interop reference: `MaterialApp` wrapper (existing GoRouter) → `ShadcnApp` is a drop-in when
the migration is complete; keep GoRouter (shadcn_flutter has explicit GoRouter docs).

---

## 6. Alternatives Summary (documented, not adopted)

- **Forui** (`duobaseio/forui`): more stars (2.2k), MIT, 40+ widgets, theme CLI, i18n,
  hooks support. Rejected as primary because it is not shadcn/ui-native (design parity risk)
  and relies on Flutter Material primitives. Revisit if shadcn_flutter stalls.
- **Syzygy UI**: zero-dependency, 79 components, but brand-new (July 2026) — no track record.
- **material_design**: M3 type-safe contract — overkill; shadcn_flutter already enforces tokens.
- **Fluent UI / material-3-community** packages: wrong visual language vs the web product.
