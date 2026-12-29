# Implementation plan: time zone setting, offline and sync

Prepares the app for the API contract in `documentation/api` (`00_conventions.md` time zone, `03_sync.md`). Everything below can be built and tested before the API exists, against the JSON sources.

Effort: S = under a day, M = 1–3 days, L = 3–5 days.

## Progress

| Done (2026-11-07) | Where |
|---|---|
| Device id, client ids, offline numbers (B1) | `base/core/utils/ethic_base_ids.dart` |
| Connectivity, corrected by real API results (B2) | `base/data/services/ethic_base_connectivity.dart`, `post_service_helper.dart` |
| Request timeout, `X-Device-Id` header (part of P2) | `post_service_helper.dart`, `Env.receiveTimeout` |
| Encrypted sync queue on `IsolatedHive` (B3) | `base/data/repository/local/ethic_base_sync_store.dart`, `base/data/models/sync/sync_change.dart` |
| Sync runner, transport (API + `SYNC_MOCK` dev stand-in), worker isolate, UI coordinator (B7) | `base/data/services/sync/` |
| Customers save offline-first, "Waiting to sync" tag, list refreshes in place (B4 for customers) | `features/customers/...`, `lib/app_sync.dart` |
| Sign out: needs internet, syncs first, blocked while changes are left (B9) | `auth_repository_impl.dart` |
| Tests | `test/sync_test.dart` |

| Done (2026-11-11) | Where |
|---|---|
| Time zone model (A1) | `base/core/config/app_time_zone.dart`, `PrefKeys.timeZone`, `Connections().timeZone` |
| App clock (A2): business `DateTime.now()` replaced; API dates read through `EthicBaseClock.parse` (all `data/models`, `EthicBaseJsonParser.goodDateTime`); skew from the HTTP `Date` header; sync `savedAt` in the chosen zone (`SyncChange.stamp` removed) | `base/core/utils/ethic_base_clock.dart` |
| `SettingsProvider.changeTimeZone`, `X-Time-Zone` header, `lang` in every request body, zone passed to the sync worker (A3) | `settings_provider.dart`, `post_service_helper.dart`, `ethic_base_repository.dart`, `ethic_base_sync_worker.dart` |
| Preferences to the server through the sync queue (entity `preferences`), applied from `Auth/Login` `user.lang` / `user.timeZone` (A4) | `features/settings/data`, `domain`; `AccountProvider`; `login_screen.dart` |
| "Language and region" section, time zone card and sheet, strings in all 5 ARB files (A5) | `settings_time_zone_card.dart` |
| Home reloads in place on a new zone (A6, without the B5 cache part) | `dashboard_screen.dart`, `DashboardProvider.loadedIn` |
| Tests (A7) | `test/ethic_base_clock_test.dart`, `test/settings_test.dart` |

A wall time from `EthicBaseClock` is a local-flagged `DateTime` holding the zone's fields (not UTC-flagged as A2 first said), so it compares with the `DateTime(y, m, d)` days used across the app.

Next: background sync with the app closed (B14), Settings Sync card and conflict sheet (B8), read-through cache (B5), masters for offline pickers (B6), then vendors, invoices, receipts and purchases.

---

## 0. Prerequisites

| # | Item | Why | Owner |
|---|---|---|---|
| P1 | Approval to add new base pieces not in the reference repo (`EthicBaseClock`, `EthicBaseConnectivity`, `EthicBaseSyncQueue`, `EthicBaseSyncService`) | `CLAUDE.md`: base mirrors the reference; these are additions, not changes to reference files | Owner |
| P2 | Base network changes from the API docs: `statusCode` / `statusMessage` / `response` model, timeouts on `http` calls, headers `X-Device-Id`, `X-Time-Zone`, `Idempotency-Key`, `lang` in the body | Sync decides "offline" from `NetworkException` / `TimeoutException`; today `http` has no timeout, so a dead network can hang | App |
| P3 | Device id: UUID made on first launch, kept in `EthicBaseSecureStorage` (`deviceIdKey`) | Sent as `X-Device-Id`, part of offline numbers | App |
| P4 | Backend agrees: `Sync/Push`, `Sync/Pull`, `version` on records, `clientId` idempotency, `Auth/Preferences.timeZone`, `App/Config.timeZones`, HTTP `Date` header | Contract | Backend |
| P5 | Product decisions: which entities save offline in MVP (proposed: customers, vendors, invoices, receipts, purchases, purchase payments); background sync with the app closed is required; sign out needs internet | Scope | Owner (decided) |
| P6 | iOS: Background Modes capability (Background fetch, Background processing) and a `BGTaskScheduler` task id in `Info.plist`; an Apple developer account to test on a device | Background sync on iOS | App |

## Packages

| Package | Use | When |
|---|---|---|
| `connectivity_plus` | Network on/off events | Phase B |
| `uuid` | `clientId`, device id (or `Random.secure` if you prefer no package) | Phase A |
| `path_provider` | Keep offline attachments (photos, PDFs) until upload | Phase D |
| `dio` | Upload of queued attachments (already the agreed upload client) | Phase D |
| `workmanager` | Background sync with the app closed (Android WorkManager, iOS BGTaskScheduler) | Phase B (B14) |

Not needed:
- `timezone`: the seven zones have fixed offsets and none uses daylight saving, so a fixed `Duration` is exact.
- `sqflite` / `drift`: Hive CE is already set up with encryption.

All of the above are allowed by `CLAUDE.md` (only `localstorage`, `logger`, `mocktail`, `flutter_lints` are excluded).

Platform:
- **Android:** confirm `ACCESS_NETWORK_STATE` is merged into the manifest (`connectivity_plus` declares it).
- **iOS:** nothing extra.

---

## Part 1: Time zone and language in Settings

### A1. Time zone model (S)

New `lib/base/core/config/app_time_zone.dart`:

```dart
enum AppTimeZone {
  saudiArabia('Asia/Riyadh', 'SA', Duration(hours: 3)),
  uae('Asia/Dubai', 'AE', Duration(hours: 4)),
  oman('Asia/Muscat', 'OM', Duration(hours: 4)),
  qatar('Asia/Qatar', 'QA', Duration(hours: 3)),
  bahrain('Asia/Bahrain', 'BH', Duration(hours: 3)),
  india('Asia/Kolkata', 'IN', Duration(hours: 5, minutes: 30)),
  malaysia('Asia/Kuala_Lumpur', 'MY', Duration(hours: 8));

  const AppTimeZone(this.id, this.country, this.offset);
  final String id;
  final String country;
  final Duration offset;

  static const AppTimeZone fallback = saudiArabia;
  static AppTimeZone parse(String? id) =>
      values.firstWhere((z) => z.id == id, orElse: () => fallback);
}
```

- Add `PrefKeys.timeZone`.
- Add `Connections().timeZone` (an `AppTimeZone`, default Saudi Arabia), next to `languageCode`.

### A2. App clock (M)

New `lib/base/core/utils/ethic_base_clock.dart`, a static class like `EthicBaseHaptics`:

| Member | Does |
|---|---|
| `now()` | Wall time in the chosen zone: `DateTime.now().toUtc() + _skew + zone.offset`, returned as a UTC-flagged `DateTime` holding the zone's wall-clock fields |
| `today()` | `DateUtils.dateOnly(now())` |
| `toZone(DateTime instant)` | Server date-time (parsed with its offset) to wall time in the chosen zone |
| `iso(DateTime wall)` | `2026-11-06T14:05:00+03:00` for requests |
| `date(DateTime wall)` | `yyyy-MM-dd` |
| `syncWithServer(DateTime serverUtc)` | Sets `_skew` = server minus device. Called from `App/Config.serverTime` and the HTTP `Date` header |

- Keep `_skew` in prefs, so it survives offline restarts.
- Replace `DateTime.now()` where it means business time:

| File | Line | Use |
|---|---|---|
| `invoices/data/models/invoice_draft_factory.dart` | 16 | New invoice date / time |
| `invoices/data/repository/remote/invoices_repository_impl.dart` | 241 | Clone date |
| `invoices/presentation/provider/new_invoice/new_invoice_provider.dart` | 948 | Payment date |
| `invoices/presentation/screen/widgets/invoice_parts.dart` | 344 | Date picker bounds |
| `purchase/presentation/provider/new_purchase/new_purchase_provider.dart` | 196 | Purchase dates |
| `purchase/presentation/screen/purchase_scan_check_screen.dart` | 319 | Date check |
| `customers/presentation/screen/customer_invoices_screen.dart` | 107, 125 | Today / picker last date |
| `customers/data/repository/remote/customers_repository_impl.dart` | 219 | Export file stamp |
| `dashboard/presentation/screen/widgets/home/dashboard_header.dart` | 218–234 | Greeting / clock |

- Leave as is: haptics throttle, cache `savedAt`, scan id stamps. Those are device time, not business time.
- Reports and the dashboard already take "today" from the server's `asOf`; no change.

### A3. SettingsProvider (S)

In `SettingsProvider`, next to `changeLocale`:

```dart
AppTimeZone timeZone = _initialTimeZone(); // prefs, else saudiArabia; sets Connections().timeZone

void changeTimeZone(AppTimeZone zone) {
  if (zone == timeZone) return;
  timeZone = zone;
  Connections().timeZone = zone;
  EthicBasePrefs.setString(PrefKeys.timeZone, zone.id);
  notifyListeners();
}
```

- `PostServiceHelper._requestHeaders` adds `'X-Time-Zone': Connections().timeZone.id`.
- `EthicBaseRepository` adds `lang` to the body params.

### A4. Saving the preferences to the server (S)

The base layer cannot call feature use cases, so the call lives in the settings feature:

- `features/settings/domain/repository/settings_repository.dart`, with `savePreferences({String? lang, String? timeZone, ...callbacks})`.
- `features/settings/data/repository/remote/settings_repository_impl.dart`, which calls `performRequest(urlExtension: 'Auth/Preferences')`. Offline, it goes through the sync queue (Part 2) as entity `preferences`, op `update`.
- `features/settings/domain/usecase/settings_use_case.dart`.
- `AccountProvider` (or a new `PreferencesProvider`) calls `SettingsProvider.changeTimeZone` / `changeLocale` and then `SettingsUseCase().savePreferences(...)`.
- After sign in: if `user.timeZone` / `user.lang` from `Auth/Login` differ from the local values, apply the server's values (they follow the user to a new phone).

### A5. Settings screen (M)

- Rename the section label "Language" to "Language and region", or add a "Region" section under it.
- New `SettingsTimeZoneCard` (in `settings/presentation/screen/widgets/`), built like `SettingsLanguageCard`:
  - It shows the current country flag (`base/core/utils/country_flag.dart`), name and `GMT+3`.
  - Tapping it opens a sheet listing the 7 zones.
- Use `EthicBasePressable` (fires `selection`); no extra haptics.
- Spacing from `AppThemeTokens`, directional insets. Follow `instructions_for_ui.md`.
- Labels from ARB: 7 country names + "Time zone" + "Times and today's date follow this zone". Add them to all 5 ARB files.
- Later, when `App/Config.timeZones` exists, the sheet may use its translated labels; the enum stays the source of the allowed list.

### A6. Reload on change (S)

When language or time zone changes:
- Clear the response cache entries for the old value (Part 2, B5 keys include both).
- Providers on screen refresh in place, without a shimmer flash (`no-flash-on-return`).

### A7. Tests (S)

- `ethic_base_clock_test.dart`: offsets for all 7 zones, a day boundary (23:30 Riyadh is the next day in Kuala Lumpur), skew applied, `iso()` format.
- `settings_test.dart`: `changeTimeZone` saves and updates `Connections`.

**Part 1 total: about 4–5 days.**

---

## Part 2: Offline and sync

### Design in one picture

```
Provider ─▶ UseCase ─▶ RepositoryImpl
                          │ save
                          ▼
                 EthicBaseSyncQueue (Hive box "sync_queue")   ◀── pending records merged into lists
                          │
          EthicBaseSyncService.run()  ◀── reconnect · app start · pull-to-refresh · every 15 min
             1. upload queued files (dio)
             2. POST Sync/Push  ──▶ results per clientId ──▶ SyncEntityHandler (feature)
             3. GET  Sync/Pull  ──▶ changes per entity   ──▶ SyncEntityHandler (feature)
```

`base/` holds the queue, the service and the handler interface. Each feature registers its handler, so `base/` never imports `features/`.

### B1. Device id and client ids (S)

- `EthicBaseSecureStorage.deviceIdKey`, created on first launch in `main` (after `EthicBaseDb().init()`).
- `EthicBaseIds.newClientId()` (UUID v4).
- `EthicBaseIds.offlineNumber(prefix)`, giving `OFF-6D1F-0003`. The sequence is kept in prefs.

### B2. Connectivity (S)

New `lib/base/data/services/ethic_base_connectivity.dart`, a singleton `ChangeNotifier`:
- `isOnline`: `connectivity_plus` says a network exists, and the last API call did not fail with `NetworkException`.
- It reports going back online (offline → online) to `EthicBaseSyncService`.
- `PostServiceHelper` reports success or `NetworkException` so `isOnline` stays true to reality (Wi-Fi without internet).

### B3. Storage (M)

In `EthicBaseDb.init()`, open two more encrypted boxes (new `DbKeys`):

| Box | Holds |
|---|---|
| `sync_queue` | One entry per change, key = `clientId`, value = JSON below |
| `sync_meta` | Pull `cursor`, `lastPushAt`, `lastPullAt`, offline number sequence |

Queue entry (same as `Sync/Push` change, plus local state):

```json
{
  "clientId": "2b8f…", "seq": 12, "entity": "invoices", "op": "create",
  "id": null, "baseVersion": null, "dependsOn": ["…"],
  "savedAt": "2026-11-06T10:15:00+03:00",
  "data": { },
  "files": [{ "localPath": "…/f1.jpg", "fileId": null, "purpose": "invoiceAttachment" }],
  "state": "pending", "attempts": 0, "error": null
}
```

`state`: `pending`, `sending`, `conflict`, `rejected`.

New `lib/base/data/repository/local/ethic_base_sync_queue.dart`, static methods like `EthicBasePrefs`:
- `add`, `update`, `remove`, `pending()` (in `seq` order), `byEntity(entity)`, `count`, `watch` (stream for badges).
- `useMemory()` for tests, the same way `EthicBasePrefs.useMemory` works.

### B4. Saving offline-first (M)

Add to `EthicBaseRepository`:

```dart
/// Saves through the queue: stores the change, then tries to send it now.
/// Online: onRequestSuccess gets the server result.
/// Offline or timeout: onSavedOffline gets the local copy; sync sends it later.
Future<void> performSave({
  required String entity,
  required String op,             // create / update / delete
  required String clientId,
  String? id,
  int? baseVersion,
  required Map<String, dynamic> data,
  List<String> dependsOn = const [],
  required String urlExtension,   // e.g. 'Invoices/Save', used when online
  required OnRequestSuccess onRequestSuccess,
  required void Function() onSavedOffline,
  required OnRequestFailure onRequestFailure,
});
```

Flow:
1. Write the entry to `sync_queue`.
2. If online, call `performRequest` with `Idempotency-Key = clientId`.
3. On success, remove the entry and call `onRequestSuccess`.
4. On `NetworkException` / `TimeoutException`, keep the entry and call `onSavedOffline`.
5. On a 400 or 422 error, remove the entry and call `onRequestFailure`. The user is still on the form and fixes it there.

Provider and screen:
- Success screens show "Saved offline. It will sync when you're back online." and the temporary `OFF-…` number.
- `Loader.success` is still used; there is no error snackbar.

Features to move to `performSave`, replacing today's local stores:

| Feature | Today | Entity |
|---|---|---|
| Customers | `customer_local_store.addSaved` | `customers` |
| Vendors | `vendor_local_store` | `vendors` |
| Invoices + receipt | `invoice_local_store` | `invoices`, `receipts` |
| Purchases + payment / settle / duty | `purchase_local_store`, session list | `purchases`, `purchasePayments`, `purchaseDuties` |
| Settings preferences | — | `preferences` |

Drafts stay as they are (device-only drafts in the cache box), not in the queue.

### B5. Offline viewing: read-through cache (M)

Add `performCachedGetRequest(...)` to `EthicBaseRepository`:
1. It calls `onCached(json)` at once with the last saved response, if any. The screen shows it with no shimmer and no flash.
2. It then calls the network and gives `onRequestSuccess(json)`, also saving the new response to the cache.
3. Offline, it skips step 2 and the screen shows "Offline · updated 2 h ago" from `savedAt`.

Cache key: `<urlExtension>?<sorted query>|<lang>|<timeZone>`, held in the existing `cache` box.

Pending records in lists:
- Repositories merge their entity's `pending` and `conflict` queue entries into list results, the same way `CustomerLocalStore.readSaved()` is merged today.
- Merged rows carry a "Waiting to sync" or "Needs attention" chip.

### B6. Masters for offline forms (M)

New invoices and purchases offline need customers, vendors, products and dropdowns.

`Sync/Pull` with `entities=customers,vendors,products,masters` stores them in one box per entity: `master_customers`, `master_vendors`, `master_products`, `master_dropdowns`, keyed by id.

Pickers (`customer_picker_sheet`, `product_picker_sheet`, `purchase_vendor_picker`, `purchase_product_picker`) read these boxes when offline. Online, they search the server.

### B7. Sync service (L)

New `lib/base/data/services/ethic_base_sync_service.dart`, a singleton `ChangeNotifier`:

| Item | Rule |
|---|---|
| Triggers | App start (after sign in), back online, pull-to-refresh, every 15 min while in foreground, after each offline save, before sign out, and in the background with the app closed (B14) |
| Single run | A second trigger during a run is coalesced into one more run |
| Order | Files → `Sync/Push` (in `seq` order, batches of 50, entries whose `dependsOn` failed are held back) → `Sync/Pull` until `hasMore` is false |
| Results | `applied` / `duplicate`: handler `onApplied(clientId, id, number, version)` swaps the local copy for the server one, then removes the entry. `conflict`: state `conflict`, server copy saved in the entry. `rejected`: state `rejected` with its message and fields. `waiting`: left for the next run |
| Retry | Back-off 30 s, 2 min, 10 min, then every run. A 401 goes through the normal one-time refresh |
| Status | `pendingCount`, `conflictCount`, `lastSyncedAt`, `running`, for the Settings card and badges |

Handler interface (base), implemented per feature:

```dart
abstract class SyncEntityHandler {
  String get entity;
  Future<void> onApplied(String clientId, Map<String, dynamic> result);
  Future<void> onPulled(List<Map<String, dynamic>> changes); // upserts and deletes
}
```

Registration: `lib/app_sync.dart` (outside `base/`) calls `EthicBaseSyncService().register([...])` from `main`.

Dependencies: an invoice for a customer created offline sends `customerClientId` and `dependsOn: [customerClientId]`. The server maps it. Locally, `onApplied` for the customer rewrites waiting entries that refer to that `clientId`.

#### Where sync runs: a worker isolate, never the UI isolate

Network waits do not block the UI, but JSON encode/decode of large pages and many Hive writes are CPU work and would drop frames. So the sync work runs in its own isolate (`dart:isolate`, no package).

| Part | Isolate | Does |
|---|---|---|
| `EthicBaseSyncService` | UI | Coordinator only: receives triggers (connectivity, app start, pull-to-refresh, timer, saves), keeps status for badges, notifies listeners. No sync work |
| `EthicBaseSyncWorker` | Worker, started after sign in with `Isolate.spawn`, kept for the session, killed on sign out | Runs `runBackgroundSync()`: file upload, `Sync/Push`, `Sync/Pull`, JSON, Hive writes, `SyncEntityHandler` calls |
| `workmanager` task (B14) | OS background isolate | Same `runBackgroundSync()` |

One function in all three places means one sync path to test.

**Worker setup**
- The UI isolate passes `RootIsolateToken.instance` plus a settings snapshot (`lang`, `timeZone`, `deviceId`, user id).
- The worker calls `BackgroundIsolateBinaryMessenger.ensureInitialized(token)`, so plugins on platform channels (`flutter_secure_storage`) work. It then opens the shared boxes through `IsolatedHive` and registers the handlers from `app_sync.dart`.
- `connectivity_plus` stays in the UI isolate and forwards "back online" as a trigger.

**Messages** (`SendPort`, plain maps)

| Direction | Message |
|---|---|
| UI → worker | `run(reason)`, `settingsChanged(lang, timeZone)`, `stop` |
| Worker → UI | `started`; `progress(sent, total)`, at most 4 per second; `applied(entity, clientId, id, number)`; `pulled(entities)`; `finished(pending, conflicts, lastSyncedAt)`; `signInNeeded`; `failed(messageKey)` |

**UI rules**

| Rule | |
|---|---|
| No waiting | No dialogs, full-screen loaders or disabled screens during sync. Typing, scrolling and new saves continue |
| Status | A small "Syncing…" or "N waiting" indicator in the Settings Sync card and on rows waiting to sync. No snackbar for a normal sync |
| Lists | Providers listen to `applied` / `pulled` for their entity and refresh in place: same scroll position, no shimmer (`no-flash-on-return`). An `OFF-…` number changes to the real number on the same row |
| Errors | Background sync errors never show the error snackbar. They show as "Needs attention" on the item and in the Sync card |
| The one wait | Sign out (B9) waits for sync by design, with a progress dialog that can be cancelled |

**Working with saves made at the same moment**
- An online save (B4) is the user's own request. It runs on the UI isolate with the usual button loader, and marks its entry `sending`.
- The worker skips entries in `sending` that are less than 2 minutes old.
- `Idempotency-Key = clientId` makes a double send harmless.
- `sync_meta.runLock` is shared with the `workmanager` task, so the foreground worker and an Android background run never sync at the same time.

**Check**
- In `flutter run --profile` with the performance overlay, pull 2,000 customers while scrolling a list.
- No UI-thread frame over 16 ms should come from sync.

### B8. Conflicts and rejected changes (M)

- Settings gets a "Sync" card: last synced, number waiting, a **Sync now** button, and a "Needs attention" list.
- Each item opens a sheet: "Changed on another device" (shows the server values against yours) with **Keep server copy** / **Apply mine again**. Applying again re-queues the change with the new `baseVersion`.
- A rejected item opens the saved form with the server's field errors marked.

### B9. Sign out and user switch (S)

Sign out needs internet. It never runs offline, so nothing saved offline can be lost by signing out.

| Step | Rule |
|---|---|
| 1. Offline | The Sign out button stays visible; tapping it shows "Connect to the internet to sign out" (`EthicBaseSnackBar` warning, `confirm` haptic). Nothing is cleared |
| 2. Online | Runs `EthicBaseSyncService().run()` first, with a progress dialog "Syncing N changes…" |
| 3. Queue still has items (`conflict`, `rejected`, or the connection dropped) | Blocks: "Resolve N changes before signing out", opens the Sync card's "Needs attention" list. No "sign out anyway" |
| 4. Queue empty | Calls `Auth/Logout`. If it fails (network, timeout), stay signed in and show the error |
| 5. Logout success | Cancels background tasks (B14), clears tokens, `sync_queue`, `sync_meta`, `master_*`, `cache`, offline files. Prefs (language, time zone, theme) and the device id stay |

Forced sign out (refresh fails with `1004`, session expired):
- The queue is kept, tagged with the `userId` that made each entry.
- The same user signing in again continues syncing.
- A different user signing in on this phone cannot see or send those entries. The sign-in screen then shows "N unsynced changes belong to another user"; that user must sign in to sync them.
- Background sync stops while no user is signed in.

`AuthRepositoryImpl.logout` changes from local-only (`_session.clear()`) to the steps above. The Settings sign-out confirm text changes to "Your changes are synced. You will need to sign in again."
- Prefs (language, time zone, theme) and the device id stay.

### B10. Not offline (S)

ZATCA clearance, exports, share links and PDF downloads:
- Check `EthicBaseConnectivity.isOnline` first.
- Show "Needs internet" (an `EthicBaseSnackBar` warning). They are never queued.

### B11. Attachments offline (M, after `dio` is in)

- Picked files are copied into `path_provider` app documents (`offline_files/<clientId>/`) and listed in the entry's `files`.
- Sync uploads them with `Files/Upload` (purpose and clientId), puts the returned `fileId` into `data.attachments`, then pushes. Local copies are deleted after `applied`.

### B14. Background sync (L)

Offline saves are sent even when the app is closed. Package `workmanager`.

**Tasks**

| Task | Android (WorkManager) | iOS (BGTaskScheduler) |
|---|---|---|
| `syncSoon`: one-off, queued after every offline save | Runs as soon as a network is available (`NetworkType.connected`), even after the app was swiped away or the phone restarted. Exponential back-off on failure. `ExistingWorkPolicy.keep` | `BGProcessingTask` with `requiresNetworkConnectivity`. iOS picks the time |
| `syncPeriodic`: every 15 min (the Android minimum) | Periodic work with network constraint, `batteryNotLow` | `BGAppRefreshTask`. iOS decides how often, based on how much the user opens the app |

iOS limits, to tell the owner and testers:
- iOS does not guarantee when background tasks run.
- Nothing runs after the user force-quits the app until they open it again.
- A refresh task gets about 30 seconds.

The foreground triggers (B7) stay, so opening the app always syncs.

**Entry point**

New `lib/app_background.dart`, outside `base/` because it registers feature handlers:
- A top-level `callbackDispatcher` with `@pragma('vm:entry-point')`.
- It sets up the isolate:
  - `DartPluginRegistrant.ensureInitialized()`
  - open the database
  - load `Connections().languageCode` / `timeZone` from prefs (no `SettingsProvider` in the background)
  - register handlers from `app_sync.dart`
  - then `EthicBaseSyncService().run(background: true)`.
- `main` calls `Workmanager().initialize(callbackDispatcher)`.
- Tasks are registered after sign in and cancelled on sign out.

**Rules for the background isolate**

| Item | Rule |
|---|---|
| Hive across isolates | The UI and the background task can run at the same time. Open the sync, master and cache boxes with hive_ce's `IsolatedHive` in both isolates; a plain `Hive` box must not be opened by two isolates |
| One run at a time | `sync_meta.runLock` = `{ isolate, startedAt }`, ignored after 2 min. A run that finds the lock exits; the next trigger tries again |
| Secure storage on iOS | Tokens, Hive key and device id written with `KeychainAccessibility.first_unlock`, or the task cannot read them while the phone is locked. Existing values must be rewritten once on upgrade |
| Time budget | 25 s on iOS, 8 min on Android. Push in batches of 20; stop at the budget. Entries are separate, so a stopped run loses nothing |
| What runs | Upload files and `Sync/Push` first. Pull only masters (`customers`, `vendors`, `products`, `masters`); the full pull runs in the foreground |
| Token | Same one-time refresh as the foreground. On `1004`, stop and set `sync_meta.signInNeeded`; the app shows the sign-in screen on next open. No notification |
| UI | When the app comes to the foreground, `EthicBaseSyncService` re-reads the queue and the badges and lists update in place |
| Logs | `dart:developer` `log` only, nothing with tokens or data |

**Platform setup**

Android:
- Nothing beyond the `workmanager` defaults; it does not need `RECEIVE_BOOT_COMPLETED` handling of its own.

iOS:
- Background Modes: *Background fetch*, *Background processing*.
- `Info.plist` `BGTaskSchedulerPermittedIdentifiers`: `com.ethicfin.pro.syncSoon`, `com.ethicfin.pro.syncPeriodic`.
- Register the tasks in `AppDelegate.swift`, as the `workmanager` iOS setup describes.

**Testing**

Android:
- Kill the app, turn on flight mode, turn it off.
- Check that the server received the record within a minute.
- `adb shell dumpsys jobscheduler` shows the job.

iOS:
- In the Xcode debugger, `e -l objc -- (void)[[BGTaskScheduler sharedScheduler] _simulateLaunchForTaskWithIdentifier:@"com.ethicfin.pro.syncSoon"]`.

Unit:
- `callbackDispatcher` logic is in a plain function `runBackgroundSync()` that tests call directly with `useMemory()` storage.

### B12. Messages (S)

New keys in all 5 ARB files and `MessageResolver`:
- savedOffline, waitingToSync, needsAttention, syncNow, lastSynced, offlineUpdatedAgo, needsInternet, conflictTitle, keepServerCopy, applyMineAgain.
- signOutNeedsInternet, signOutSyncing, signOutResolveFirst, unsyncedOtherUser, signOutConfirmMessage (new text).

### B13. Tests (M)

| Test | Checks |
|---|---|
| `sync_queue_test.dart` | Order, `dependsOn` held back, states |
| `sync_service_test.dart` | Fake push/pull results (applied, duplicate, conflict, rejected, waiting); single run; retry back-off; worker messages update status; `sending` entries skipped |
| `sign_out_test.dart` | Offline: blocked, nothing cleared. Online with conflicts: blocked. Online, queue empty: `Auth/Logout` then everything cleared. Logout call fails: still signed in |
| `background_sync_test.dart` | `runBackgroundSync()` with a held lock exits; budget stops between batches; `1004` sets `signInNeeded` |
| `offline_save_test.dart` | `performSave` with a fake `NetworkException` gives `onSavedOffline` and one queue entry; online gives `onRequestSuccess` and an empty queue |
| Feature tests | Pending rows merged into the customer and invoice lists |

Use `EthicBasePrefs.useMemory()` / `EthicBaseSyncQueue.useMemory()`. Swap `UseCase.repository` as today.

**Part 2 total: about 4–5 weeks for one developer (background sync adds about a week, mostly iOS setup and device testing).**

---

## Order of work

| Step | Work | Needs |
|---|---|---|
| 1 | P2 base network changes, P3 device id | — |
| 2 | A1–A3 time zone model, clock, provider | 1 |
| 3 | A5 Settings card, A7 tests | 2 |
| 4 | B2 connectivity, B3 storage, B1 ids | 1 |
| 5 | B4 `performSave` + customers as the first entity (end to end with a mock push) | 4 |
| 6 | B7 sync service (UI-isolate coordinator + worker isolate) with mock `Sync/Push` / `Sync/Pull` sources | 5 |
| 7 | B5 read-through cache, B6 masters | 6 |
| 8 | Remaining entities: vendors, invoices, receipts, purchases | 7 |
| 9 | B8 conflicts, B9 sign out, B10, B12 | 8 |
| 10 | A4 preferences to server, A6 reload on change | 6 |
| 11 | B11 attachments (with `dio`) | 6 |
| 12 | B14 background sync (Android first, then iOS on a device) | 6, 9 |

Until the API exists, the mock JSON sources return the documented `{ statusCode, statusMessage, response }` shape (including `Sync/Push` results). Switching to the server then only changes `API_BASE_URL` and the repository source.

## Done when

- [ ] The time zone picked in Settings changes the shown times, "today" on new invoices and purchases, and the `X-Time-Zone` header. It survives a restart and comes back after sign in on another phone.
- [ ] With flight mode on: a customer, an invoice for that customer, and a receipt can all be saved. They show "Waiting to sync" in their lists, and pickers still work.
- [ ] Back online: all three sync in order, temporary numbers become real numbers, and nothing is duplicated when the connection drops mid-push.
- [ ] A change made on two phones shows a conflict, and both choices work.
- [ ] Sign out offline is refused and clears nothing; online it syncs first, and is blocked while any change needs attention.
- [ ] With the app killed: a record saved offline reaches the server after the network returns, with no app open (Android within minutes; iOS when the OS runs the task).
- [ ] While a large sync runs, the app scrolls and saves normally: no dialog, no frame drops from sync in the profile overlay.
- [ ] `flutter analyze` is clean and the new tests pass.
