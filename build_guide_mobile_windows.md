# EthicFin Pro — Mobile & Windows Build Guide

Nov 12, 2026 · Online version: https://claude.ai/artifact/XHGSy5e77crvVrdNZW5Xzz

## Overview

EthicFin Pro ships as two apps built from one repository: a Material app for Android and iOS (live today) and a Fluent UI app for Windows (new). Both apps share the same data, domain and state code. Only the screens, theme and router differ.

- **Stack:** Flutter 3.47.5 / Dart 3.13.4 (pinned in `.fvmrc`), Riverpod 3, go_router, Hive CE, `http`.
- **Languages:** en, ar, ur, hi, ms (ar and ur are right to left) on every platform.
- **Status:** the repository is a single package today (`ethicfin_pro`). The workspace layout below is the target; the migration steps are in the last section.

## Repository layout

The repository is a Pub workspace: one root `pubspec.yaml`, one `pubspec.lock`, one `flutter pub get` for everything.

```
phase2/
  pubspec.yaml              workspace root, no code
  analysis_options.yaml     shared lint rules
  .fvmrc  CLAUDE.md  README.md
  packages/
    ethicfin_core/          base/core, base/data, features/*/data, features/*/domain, l10n
    ethicfin_state/         EthicBaseProvider, loader_value, feature providers
  apps/
    mobile/                 Material UI + android/ ios/ web/ .env.*
    windows/                Fluent UI + windows/ .env.*
```

| Package | Holds | May import |
| --- | --- | --- |
| `ethicfin_core` | models, repositories, use cases, Hive, prefs, secure storage, sync, ARB files, `RouteNames` | Dart and plugins only |
| `ethicfin_state` | `ChangeNotifier` providers | `ethicfin_core` |
| `apps/mobile` | Material screens, `AppTheme`, `go_router` paths, `EthicBaseView` | both packages |
| `apps/windows` | Fluent screens, Fluent theme, `go_router` paths, desktop view base | both packages |

Imports only point down the table. A package never imports from an app, and the two apps never import from each other.

Root `pubspec.yaml`:

```yaml
name: ethicfin_workspace
publish_to: none
environment:
  sdk: ^3.13.0
workspace:
  - packages/ethicfin_core
  - packages/ethicfin_state
  - apps/mobile
  - apps/windows
```

Each member's `pubspec.yaml` adds `resolution: workspace` and lists only the packages it uses. Apps depend on the shared packages with `ethicfin_core: any`; the workspace resolves them to the local copies.

## Prerequisites

Every machine needs FVM with Flutter 3.47.5 (`fvm use` reads `.fvmrc`). The rest depends on the target.

| Target | Build machine | Tools |
| --- | --- | --- |
| Android | Windows, macOS or Linux | Android Studio, Android SDK, JDK 17, NDK 28.2 (Flutter's pinned version; do not change `ndkVersion` to fit a local install) |
| iOS | macOS only | Xcode, CocoaPods, an Apple Developer account for signing |
| Windows | Windows 10 or later | Visual Studio 2022 with the "Desktop development with C++" workload |

Run `flutter doctor` after installing; each target you build for must show a green tick.

Config lives in `.env` files passed with `--dart-define-from-file`. They hold settings only, never secrets. `.env.prod` stays out of git; copy `.env.example` to create it.

## Android and iOS

Run every command from `apps/mobile` (today: the repository root). The demo login is `demo` / `demo123`.

**Run in development**

```sh
fvm use
flutter pub get            # also generates localizations
flutter run --dart-define-from-file=.env.dev
```

**Build for release**

```sh
# Android: Play Store bundle
flutter build appbundle --obfuscate --split-debug-info=build/symbols --dart-define-from-file=.env.prod

# iOS: App Store archive (macOS only)
flutter build ipa --obfuscate --split-debug-info=build/symbols --dart-define-from-file=.env.prod
```

| Output | Path | Upload to |
| --- | --- | --- |
| Android bundle | `build/app/outputs/bundle/release/app-release.aab` | Google Play Console |
| iOS archive | `build/ios/ipa/*.ipa` | App Store Connect (Transporter or Xcode) |
| Debug symbols | `build/symbols/` | keep with each release to read crash stack traces |

The version comes from `version:` in the app's `pubspec.yaml` (`1.0.0+1` = name 1.0.0, build 1). Raise the build number on every store upload.

## Windows

The Windows app uses `fluent_ui` with `FluentApp.router`, a `NavigationView` sidebar instead of the bottom tab bar, and the same `go_router` route names as mobile.

**One-time setup**

```sh
flutter create --platforms=windows --org <your.org> apps/windows
cd apps/windows
flutter pub add fluent_ui
```

Then add `resolution: workspace` and the `ethicfin_core` and `ethicfin_state` dependencies to `apps/windows/pubspec.yaml`, and list the app in the root workspace.

**Run and build** (from `apps/windows`)

```sh
flutter run -d windows --dart-define-from-file=.env.dev
flutter build windows --release --obfuscate --split-debug-info=build/symbols --dart-define-from-file=.env.prod
```

The build lands in `build/windows/x64/runner/Release/`. Ship that whole folder (the `.exe`, its DLLs and `data/`), not the `.exe` alone. For an installer or the Microsoft Store, package it as MSIX with the `msix` dev package (`dart run msix:create`). Installs outside the Store need a code-signing certificate.

**What behaves differently on Windows**

| Area | Mobile | Windows |
| --- | --- | --- |
| Secure storage | Keychain / Keystore | Windows Credential Manager |
| Biometric login (`local_auth`) | Face ID, fingerprint | Windows Hello |
| `image_picker` | camera and gallery | file picker only, no camera (affects purchase scan) |
| Haptics | `EthicBaseHaptics` | no effect; calls are safe to leave in |
| Request error display | SnackBar | Fluent `InfoBar` |
| Layout | cards, bottom sheets, FAB | tables, command bar, side panes, hover and keyboard shortcuts |

Test right-to-left (ar, ur) on Windows early; Fluent widgets follow `Directionality` but custom layouts must use `EdgeInsetsDirectional` as on mobile.

## Startup flow: splash to home

The app opens on Splash, which sends a first-time user to Onboarding, a signed-out user to Login and a signed-in user straight to Home.

```
Splash
  ├─ first run  ──► Onboarding ──► Login ──► Home
  ├─ signed out ──► Login ──► Home
  └─ signed in  ──► Home
```

The same four features in the workspace. Mobile files are today's; Windows files are the planned equivalents.

```
phase2/
├── packages/
│   ├── ethicfin_core/                                    data + domain, no UI
│   │   └── lib/
│   │       ├── base/
│   │       │   └── core/
│   │       │       └── router/
│   │       │           └── route_names.dart              splash, onboarding, login, home
│   │       └── features/
│   │           ├── onboarding/
│   │           │   ├── data/
│   │           │   │   └── repository/
│   │           │   │       ├── local/
│   │           │   │       │   └── onboarding_local_source.dart
│   │           │   │       └── remote/
│   │           │   │           └── onboarding_repository_impl.dart
│   │           │   └── domain/
│   │           │       ├── repository/
│   │           │       │   └── onboarding_repository.dart
│   │           │       └── usecase/
│   │           │           └── onboarding_usecase.dart
│   │           ├── auth/
│   │           │   ├── data/
│   │           │   │   ├── models/
│   │           │   │   │   └── user_model.dart
│   │           │   │   └── repository/
│   │           │   │       ├── local/
│   │           │   │       │   ├── biometric_local_source.dart
│   │           │   │       │   ├── profile_photo_local_source.dart
│   │           │   │       │   ├── remembered_user_source.dart
│   │           │   │       │   ├── session_local_source.dart
│   │           │   │       │   └── users_json_source.dart
│   │           │   │       └── remote/
│   │           │   │           └── auth_repository_impl.dart
│   │           │   └── domain/
│   │           │       ├── repository/
│   │           │       │   └── auth_repository.dart
│   │           │       └── usecase/
│   │           │           └── auth_usecase.dart
│   │           └── dashboard/
│   │               ├── data/
│   │               │   ├── models/
│   │               │   │   └── dashboard_model.dart
│   │               │   └── repository/
│   │               │       ├── local/
│   │               │       │   ├── dashboard_json_source.dart
│   │               │       │   └── dashboard_period_source.dart
│   │               │       └── remote/
│   │               │           └── dashboard_repository_impl.dart
│   │               └── domain/
│   │                   ├── repository/
│   │                   │   └── dashboard_repository.dart
│   │                   └── usecase/
│   │                       └── dashboard_usecase.dart
│   │
│   └── ethicfin_state/                                   providers, shared by both apps
│       └── lib/
│           └── features/
│               ├── splash/
│               │   └── splash_provider.dart
│               ├── onboarding/
│               │   └── onboarding_provider.dart
│               ├── auth/
│               │   └── login_provider.dart
│               └── dashboard/
│                   ├── home/
│                   │   └── dashboard_provider.dart
│                   └── modules/
│                       └── modules_provider.dart
│
└── apps/
    ├── mobile/                                           Material UI (today's screens)
    │   └── lib/
    │       ├── main.dart
    │       ├── app.dart
    │       ├── app_router.dart
    │       └── features/
    │           ├── splash/
    │           │   └── screen/
    │           │       ├── splash_screen.dart
    │           │       └── widgets/
    │           │           └── splash_logo.dart
    │           ├── onboarding/
    │           │   └── screen/
    │           │       ├── onboarding_screen.dart
    │           │       └── widgets/
    │           │           ├── onboarding_page.dart
    │           │           ├── page_dots.dart
    │           │           └── illustrations/
    │           │               ├── intro_loop_builder.dart
    │           │               ├── live_chart_illustration.dart
    │           │               ├── modules_orbit_illustration.dart
    │           │               └── secure_shield_illustration.dart
    │           ├── auth/
    │           │   └── screen/
    │           │       ├── login_screen.dart
    │           │       └── widgets/
    │           │           ├── fingerprint_button.dart
    │           │           ├── google_mark.dart
    │           │           ├── language_toggle.dart
    │           │           ├── login_form.dart
    │           │           └── login_hero.dart
    │           └── dashboard/
    │               └── screen/
    │                   ├── dashboard_shell.dart          bottom tab bar
    │                   ├── dashboard_screen.dart         Home
    │                   ├── modules_screen.dart
    │                   ├── coming_soon_screen.dart
    │                   └── widgets/
    │                       ├── dashboard_card.dart
    │                       ├── dashboard_card_head.dart
    │                       ├── dashboard_figures.dart
    │                       ├── dashboard_insight.dart
    │                       ├── dashboard_labels.dart
    │                       ├── dashboard_motion.dart
    │                       ├── dashboard_pills.dart
    │                       ├── dashboard_summary_card.dart
    │                       ├── dashboard_summary_shimmer.dart
    │                       ├── fill_bar.dart
    │                       ├── charts/
    │                       │   ├── chart_legend.dart
    │                       │   ├── chart_scrub.dart
    │                       │   ├── chart_tooltip.dart
    │                       │   ├── daily_sales_chart.dart
    │                       │   ├── expense_donut_chart.dart
    │                       │   └── grouped_bar_chart.dart
    │                       ├── home/
    │                       │   ├── business_overview_card.dart
    │                       │   ├── cash_accounts_sheet.dart
    │                       │   ├── cash_position_card.dart
    │                       │   ├── customers_pulse_card.dart
    │                       │   ├── dashboard_header.dart
    │                       │   ├── dashboard_shimmer.dart
    │                       │   ├── due_balance_card.dart
    │                       │   ├── expense_breakdown_card.dart
    │                       │   ├── profit_or_loss_card.dart
    │                       │   ├── quick_actions_row.dart
    │                       │   ├── sales_glance.dart
    │                       │   ├── todays_focus.dart
    │                       │   ├── zatca_card.dart
    │                       │   └── sales_performance/
    │                       │       ├── daily_lens.dart
    │                       │       ├── lens_parts.dart
    │                       │       ├── monthly_lens.dart
    │                       │       ├── profit_loss_lens.dart
    │                       │       └── sales_performance_card.dart
    │                       ├── modules/
    │                       │   ├── all_menus_hero.dart
    │                       │   ├── invoice_draft_card.dart
    │                       │   ├── module_grid.dart
    │                       │   └── module_shortcuts.dart
    │                       └── shell/
    │                           └── dashboard_bottom_nav.dart
    │
    └── windows/                                          Fluent UI (planned)
        └── lib/
            ├── main.dart
            ├── app.dart                                  FluentApp.router
            ├── app_router.dart
            └── features/
                ├── splash/
                │   └── screen/
                │       └── splash_page.dart
                ├── onboarding/
                │   └── screen/
                │       └── onboarding_page.dart
                ├── auth/
                │   └── screen/
                │       ├── login_page.dart
                │       └── widgets/
                │           ├── language_toggle.dart
                │           ├── login_form.dart
                │           └── windows_hello_button.dart
                └── dashboard/
                    └── screen/
                        ├── dashboard_shell.dart          NavigationView sidebar
                        ├── dashboard_page.dart           Home, cards in a wider grid
                        ├── modules_page.dart
                        └── widgets/
                            └── shell/
                                └── dashboard_nav_pane.dart
```

Splash, Onboarding and Login each own one provider; the Home shell owns two. On Windows only the `apps/windows` files are new.

## Adding a feature on both platforms

A feature is written once below the screen line and drawn twice above it. The Customers list is the example.

```
 apps/            Mobile: Material                 Windows: Fluent UI
                  customers_screen.dart            customers_page.dart
                           │                                │
                           └───────────────┬────────────────┘
                                           ▼
 ethicfin_state                    CustomersProvider
                                (one copy, used by both apps)
                                           │
                                           ▼
 ethicfin_core                      CustomersUseCase
                                        (domain)
                                           │
                                           ▼
                  CustomersRepositoryImpl  ───────►  CustomerLocalStore
                  server API through http            Hive, offline and sync
```

Only the top row is written per platform; the provider, use case and repositories are shared.

1. **Core** (`packages/ethicfin_core/lib/features/customers/`): `customer_model.dart`, `customers_repository.dart` (abstract), `customers_repository_impl.dart`, `customers_usecase.dart`, plus local Hive and JSON sources.
2. **State** (`packages/ethicfin_state/lib/features/customers/`): `customers_provider.dart` extends `EthicBaseProvider` and calls `CustomersUseCase()`. No widgets, no `BuildContext`.
3. **Mobile screen** (`apps/mobile/lib/features/customers/screen/`): `customers_screen.dart` as `EthicBaseView<CustomersProvider>`, with cards, a sort bottom sheet and an export sheet.
4. **Windows page** (`apps/windows/lib/features/customers/screen/`): `customers_page.dart` as a Fluent `ScaffoldPage` on the same `CustomersProvider`, with a table, a command bar for search, sort and export, and a detail pane instead of a new route.
5. **Routes:** add the name to `RouteNames` in core once, then a route in each app's `app_router.dart`.
6. **Strings:** add new keys to every ARB file in core (en, ar, ur, hi, ms) and to `MessageResolver` if it is an error message.

If a change touches a model, repository, use case or provider, both apps get it. If it touches only a screen, check whether the other app needs the same change.

## Migration, release and troubleshooting

**One-time migration to the workspace** (on its own branch, after committing current work)

1. Fix the four layer leaks while still one package: `menu_model.dart` imports `app_theme_tokens.dart`; `ethic_base_navigation.dart` and `ethic_base_keys.dart` are UI code in `base/core`; `EthicBaseProvider` shows the error snackbar itself (switch to an error event each app displays).
2. Create the root `pubspec.yaml` and `packages/ethicfin_core`; `git mv` core, data, domain and l10n into it; rewrite `package:ethicfin_pro/` imports.
3. Move providers into `packages/ethicfin_state`.
4. Move the rest, with `android/`, `ios/`, `web/` and `.env` files, into `apps/mobile`.
5. Create `apps/windows` (Windows section above).
6. Update `CLAUDE.md`, `README.md` and the VS Code launch configs (one per app).

Run `flutter analyze` and `flutter test` from the root after each step.

**Release checklist**

- [ ] `flutter analyze` and `flutter test` pass from the root
- [ ] Build number raised in the app's `pubspec.yaml`
- [ ] Built with `.env.prod` and `--obfuscate --split-debug-info`
- [ ] Checked in one left-to-right and one right-to-left language
- [ ] `build/symbols/` saved with the release

**Common problems**

| Symptom | Fix |
| --- | --- |
| Android build asks for a different NDK | Install NDK 28.2; do not edit `ndkVersion` |
| `flutter build windows` cannot find a compiler | Install the Visual Studio "Desktop development with C++" workload |
| `pub get` fails on a member package | The member is missing `resolution: workspace`, or its SDK range differs from the root |
| Missing `AppLocalizations` after an ARB edit | Run `flutter gen-l10n` in `packages/ethicfin_core` |
| Windows app opens without its data | The `.exe` was copied without the `data/` folder and DLLs next to it |
