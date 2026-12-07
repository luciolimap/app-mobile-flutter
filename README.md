# Orbytis Mobile Technical Assessment: Field Inspection Mini App

**English** · [Português](README.pt-BR.md)

[![CI](https://github.com/luciolimap/app-mobile-flutter/actions/workflows/ci.yml/badge.svg)](https://github.com/luciolimap/app-mobile-flutter/actions/workflows/ci.yml)

A Flutter (Android) app for a field technician: sign-in, a list of work orders, an
inspection form (text, photo and GPS), local persistence with a sync queue, and a
history with status.

## Repository structure

```
.
├── DESAFIO_CANDIDATO.md   # original assessment brief (in Portuguese)
├── CONTRATO_API.md        # mock API contract (in Portuguese)
├── mock-api/              # mock API (Node/Express) provided with the assessment
└── mobile/                # Flutter app
```

## Running it

### 1. Start the mock API

```bash
cd mock-api
npm install
npm start
```

It runs on `http://localhost:3000`. Test credentials:

| Email                      | Password   |
|-----------------------------|------------|
| `tecnico@orbytis.com.br`    | `123456`   |
| `admin@orbytis.com.br`      | `admin123` |

### 2. Run the app

```bash
cd mobile
flutter pub get
flutter run
```

The API base URL is hard-coded in `lib/core/api/api_client.dart`
(`kApiBaseUrl`). By default it points to `http://127.0.0.1:3000` (the
device's own `localhost`), intended for a **physical device** with:

```bash
adb reverse tcp:3000 tcp:3000
```

This command forwards the phone's `localhost:3000` to the computer's
`localhost:3000` over the ADB connection itself (USB or wireless). It
works even when the router isolates traffic between Wi-Fi and cable
(AP isolation), which was the case during testing.

To test on the **Android emulator** instead of a physical device,
change `kApiBaseUrl` to `http://10.0.2.2:3000` (the alias the emulator
uses to reach the host's `localhost`).

## Architecture

```
lib/
  core/
    api/          # Dio client with an auth interceptor + error normalisation
    database/     # Drift (SQLite): work order cache + inspection queue
    storage/      # flutter_secure_storage (JWT token)
    services/     # ConnectivityService, LocationService
  features/
    auth/         # sign-in, session guard, sign-out
    work_orders/  # work order list (cache-first + API refresh)
    inspection/   # inspection form (photo, GPS, draft/completion)
    sync/         # SyncService: sync queue
    history/      # local history + filter + retry
  app.dart         # dependency injection + MaterialApp
  home_shell.dart  # post-login navigation (Work Orders / History)
  main.dart
```

**State management: BLoC (`flutter_bloc`).** Each feature has its own
isolated bloc; the UI only reacts to `state` and dispatches `event`s,
with no business logic in the widgets.

**Local persistence: Drift.** A type-safe SQLite database with two tables:
`work_order_cache` (a local copy of the work order list, so it can be
viewed offline) and `inspections` (the sync queue itself). Chosen over
plain `sqflite` for typed queries and reactive streams (`watch()`), which
remove the need to manage `setState` or manual refreshes: the history
screen and the work order list update automatically whenever the
database changes.

**HTTP: Dio.** A single interceptor adds `Authorization: Bearer <token>`
to every route except `/auth/login`; errors are normalised into an
`ApiException`, distinguishing network errors, server errors and
field-level validation errors.

**Token: `flutter_secure_storage`.** Stored encrypted. `AuthGate` (in
`app.dart`) blocks the whole app until a valid session exists; without a
token, the only reachable screen is sign-in.

## Sync queue

Each inspection is created locally with a `clientId` (a UUID generated
on the device) and a `status`:

- `draft`: a draft; it is **never** sent to the API.
- `pending`: ready to sync.
- `synced`: confirmed by the server (stores the returned `serverId`).
- `failed`: the last attempt failed (a readable error message is stored
  with it).

Flow:

1. When the user taps **"Concluir inspeção"** (Complete inspection), the
   record is saved as `pending` and the app tries to sync immediately
   (`SyncService.syncAll`).
2. Without a connection, the attempt fails as normal and the item becomes
   `failed`, but it stays eligible for further attempts.
3. `SyncService` listens to `connectivity_plus`: whenever connectivity
   returns, it automatically reprocesses **all** `pending` **and**
   `failed` items.
4. The History screen has a manual sync button (the refresh icon at the
   top) and a **"Tentar novamente"** (Try again) button for each
   `failed` item.
5. Resending always reuses the same `clientId`. The mock treats this as
   idempotent (it returns the existing record instead of creating a
   duplicate), and the app sends the same request every time, so
   nothing is ever duplicated on the server.

Submissions use `multipart/form-data` (a `photo` field with the file), as
in the API's preferred contract.

## Tests

```bash
cd mobile
flutter test
```

32 BLoC, service and widget tests covering what matters most in the
assessment:

- **`SyncService`** (`test/features/sync/sync_service_test.dart`):
  success marks the item `synced` with its `serverId`; failure marks it
  `failed` with the error message; drafts are never sent; a `failed`
  item is retried on the next `syncAll()`; `retry(id)` only affects the
  target item.
- **`InspectionFormBloc`**: validation for "Complete inspection" (note at
  least the schema minimum, photo required, location required), "Save
  draft" without those requirements, the geofence warning, and applying
  the dynamic form schema (labels, options, minimum character count).
- **`AuthBloc`**: session restore, sign-in (success and failure),
  sign-out.
- **`HistoryBloc`**: loading from the local database, filtering by
  status, and manual sync and retry triggering `SyncService` correctly.
- **`WorkOrdersBloc`**: successful refresh, failure with an empty cache,
  and the cache-first behaviour (keeping cached items on screen when a
  later refresh fails, for example when the device goes offline).
- **Widget tests for the work order list**: the four UI states (loading,
  error with retry, empty, and a populated list with pt-BR labels).

### CI

`.github/workflows/ci.yml` runs `flutter analyze` + `flutter test` on
every push and pull request to `master`. It needs neither the mock API
nor an emulator: the 32 tests are pure unit and BLoC tests (in-memory
Drift database, `ApiClient` mocked with `mocktail`).

## Other features implemented

- **Geofence**: when the location is captured in the inspection form, the
  app calculates the distance to the work order's location
  (`Geolocator.distanceBetween`) and shows a warning, without blocking
  submission, if it is more than 200 m away.
- **Dark mode**: `ThemeMode.system` follows the device theme
  automatically, with a higher-contrast dark background for outdoor use.
- **Dynamic form via `form-schema`**: the inspection form calls
  `GET /work-orders/:id/form-schema` and uses the labels, minimum note
  length and condition options returned by the API instead of
  hard-coded values. The request never blocks the form: if it fails (for
  example, offline), the current defaults apply with no visible
  difference. `condition` remains optional in the UI even when the
  schema marks it as required, because the `POST /inspections` contract
  treats the field as optional.
- **Resume a draft**: the work order screen lists the local inspections
  already made for it, with a button to reopen and edit a draft instead
  of always creating a new record.
- **CI**: GitHub Actions runs `flutter analyze` + `flutter test` on every
  push and pull request (see Tests).

## What was left out, and what I would do with more time

The brief explicitly asks for a complete, well-structured flow rather
than many half-finished features. I prioritised in this order: (1) 100%
of the mandatory scope, with tests; (2) the desirable and optional items
most aligned with the role: BLoC, geofence, dark mode, dynamic form
schema and CI. A few items were left out or simplified as conscious
decisions, not for lack of time:

- **No Freezed or model code generation**: `User` and `WorkOrder` are
  plain classes with `fromJson`/`Equatable`. This avoids a second code
  generator competing with Drift's and keeps the build predictable, a
  straightforward trade-off with no loss of robustness for the
  mandatory scope.
- **No `go_router`**: the standard `Navigator` plus a simple `AuthGate`,
  which switches between `LoginPage` and `HomeShell` based on
  `AuthBloc`, covers the requirement to block routes without a token
  with far less configuration than a declarative router.
- **The sync queue treats network failures and server validation errors
  the same way** (`failed`, reprocessed automatically on the next
  `syncAll()` or on reconnection). This is deliberate: it guarantees
  that nothing is lost and everything is retried, at the cost of not
  showing the root cause in the UI. It can be refined while keeping the
  same data model.

## Licence

The app code is released under the MIT licence; see [LICENSE](LICENSE).
The assessment brief (`DESAFIO_CANDIDATO.md`), the API contract
(`CONTRATO_API.md`) and the mock API (`mock-api/`) were provided by
Orbytis as part of the assessment and are not covered by this licence.
