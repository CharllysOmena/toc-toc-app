<div align="center">

<h1>Toc Toc <sub><sup>• •</sup></sub></h1>

**Check once. Move on in peace.**

A daily checklist for the things you always second-guess (*did I lock the door? did I turn off the stove?*), with reminders at the right time and photo confirmation powered by **on-device AI**.

[Português (Brasil)](README.pt-BR.md) · **English**

![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.13-0175C2?logo=dart&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-223B33)
![State](https://img.shields.io/badge/state-BLoC%20%2B%20freezed-3E7C6C)
![AI](https://img.shields.io/badge/AI-YOLO--World%20%28LiteRT%29-3E7C6C)
![Tests](https://img.shields.io/badge/tests-24%20passing-3E7C6C)
![Analyzer](https://img.shields.io/badge/flutter%20analyze-0%20issues-3E7C6C)
![Research](https://img.shields.io/badge/research-model%20stealing-B3492E)

<img src="docs/screenshots/banner.png" alt="Toc Toc — checklist, photo check and monthly history" width="100%">

</div>

## About

Leaving home, many people get stuck in the same loop: they lock the door and, two blocks later, are no longer sure they did. The memory of a routine action is weak precisely *because* it is routine.

Toc Toc turns these actions into a **conscious, recorded moment**:

- **One check, at the right time.** Each item has a time and the days of the week it repeats. A local notification reminds you, and the check can only be registered within a **±1 hour window** around the scheduled time, so the record means "I checked it *now*", not "I ticked a box last night".
- **Proof instead of memory.** To register, you take a photo. A **YOLO-World** model running **on the device** (LiteRT) looks for the chosen object (key, wallet, stove, door…) in the image. No server, no upload: the photo never leaves the phone.
- **AI helps, it does not block.** If the model does not find the object, you can **confirm manually**. The history distinguishes automatic confirmations (✓) from manual ones (✎).
- **Peace of mind you can see.** A monthly calendar per item shows on which days the check happened.

> [!IMPORTANT]
> **Toc Toc is also a security research testbed.** Besides being a product, the app was built to study **model stealing attacks and defenses** for on-device AI. This version is the **undefended baseline**: the model ships inside the app with no protection at all. See [Security research: model stealing](#security-research-model-stealing).

## Security research: model stealing

Running the model on the device is what keeps the user's photos private, but it also hands the model itself to anyone who installs the app. Toc Toc was designed to explore this trade-off, an area of personal research interest.

**Current state: undefended baseline.** In this version, the model is completely exposed:

- `yoloworld.tflite` (≈25 MB) is bundled as a regular Flutter asset. In the release APK it sits at `assets/flutter_assets/assets/models/yoloworld.tflite` and is **byte-for-byte identical** to the file in this repository: no encryption, no obfuscation, no integrity check.
- `labels.txt` ships next to it in plain text, revealing the 22 classes and their output indices.
- Pre/post-processing (416×416 letterbox, scales, thresholds, NMS) lives in readable Dart code, so a copied model can be reused as-is.

This is intentional: an undefended baseline is the reference point against which each defense is measured.

**Roadmap**

1. **Baseline (this version):** document the attack surface of a model shipped without defenses.
2. **Extraction study:** a companion project (currently in a private repository) documents how the model can be retrieved when no defenses are in place.
3. **Defenses, one at a time:** add protection layers to the app (for example, asset encryption, obfuscation, runtime integrity checks, hardware-backed key storage, model watermarking), each paired with documentation of how it can be bypassed and at what cost to the attacker.
4. **Academic use:** consolidate the defense-versus-attack results as material for future master's research.

The guiding premise: there is currently **no catalogued method that fully protects a model running on a user's device**. Known defenses raise the cost of extraction or help prove ownership afterwards, but none prevents it entirely. The goal of this project is to measure *how much* each layer actually helps.

## Gallery

<table>
  <tr>
    <th colspan="3">Onboarding & checklist</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/01-welcome.png" width="240"><br><sub>Welcome</sub></td>
    <td align="center"><img src="docs/screenshots/02-checklist-hoje.png" width="240"><br><sub>Today: grouped by period, out-of-window items locked</sub></td>
    <td align="center"><img src="docs/screenshots/03-checklist-todos.png" width="240"><br><sub>"All" filter, including weekend-only items</sub></td>
  </tr>
  <tr>
    <th colspan="3">Creating and managing items</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04-menu-acoes.png" width="240"><br><sub>Item actions: edit, history, delete</sub></td>
    <td align="center"><img src="docs/screenshots/05-novo-item.png" width="240"><br><sub>Filled-in form: title, object, time, days</sub></td>
    <td align="center"><img src="docs/screenshots/06-escolha-objeto.png" width="240"><br><sub>22 objects the model can recognize</sub></td>
  </tr>
  <tr>
    <th colspan="3">Photo check</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/07-registrar-camera.png" width="240"><br><sub>Camera preview inside the window</sub></td>
    <td align="center"><img src="docs/screenshots/08-ia-nao-detectou.png" width="240"><br><sub>Object not detected: retry or confirm manually</sub></td>
    <td align="center"><img src="docs/screenshots/09-confirmado-manual.png" width="240"><br><sub>Manual confirmation recorded</sub></td>
  </tr>
  <tr>
    <th colspan="3">History & rules</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/10-historico.png" width="240"><br><sub>Monthly calendar: ✓ automatic, ✎ manual</sub></td>
    <td align="center"><img src="docs/screenshots/11-ja-registrado.png" width="240"><br><sub>Item already registered today</sub></td>
    <td align="center"><img src="docs/screenshots/12-fora-do-horario.png" width="240"><br><sub>Outside the time window</sub></td>
  </tr>
</table>

<sub>Screenshots taken from the web build of the app, populated with demo data (UI in Brazilian Portuguese). On web there is no on-device inference, so the photo check always falls into the "not detected" state, which is exactly the manual confirmation flow shown above.</sub>

## Features

- **Checklist for the day** with a *Today / All* filter, a registered/total counter and grouping into *Morning*, *Afternoon* and *Evening*.
- **Time-window rule**: an item can only be registered on its configured days and within ±1 h of its time; otherwise the card shows the reason (*"Outside the time window (12:30 ± 1h)"*).
- **Create and edit items**: title, object for AI checking (22 classes), time and days of the week. Validation for empty title and no selected day.
- **Weekly local reminders** (`flutter_local_notifications` + `timezone`), one per day of the week; tapping the notification opens the item's check screen, even from a cold start. Reminders are re-synced when the list loads and skipped for items already registered that day.
- **Photo check with on-device AI**: the photo is saved to the app's documents folder and analyzed by YOLO-World via LiteRT in a background isolate.
- **Manual confirmation** when the model does not find the object, recorded as `manual: true` in the history.
- **Monthly history per item** with confirmed days and an indicator of manual confirmations.
- **Onboarding that preserves deep links**: if the app is opened from a notification on first launch, the welcome screen sends the user to the original route afterwards.
- **Swipe to delete** with a confirmation dialog, pull to refresh, and an item action menu.

## Architecture

Layered architecture following the [official Flutter architecture recommendations](https://docs.flutter.dev/app-architecture), with **unidirectional data flow**: state goes *data → BLoC → UI* and events go the other way.

```mermaid
flowchart TB
    subgraph UI["presenter/ · UI layer (feature-first)"]
        direction LR
        Pages["Pages & widgets<br/>welcome · checklist · check · history"]
        Blocs["BLoCs<br/>ChecklistBloc · ChecklistFormBloc<br/>CheckBloc · HistoryBloc"]
        Pages -- "events" --> Blocs
        Blocs -- "immutable state (freezed)" --> Pages
    end

    subgraph Domain["domain/ · pure Dart"]
        direction LR
        Entities["Entities (freezed)<br/>ChecklistItem · DayTime<br/>HistoryEntry · CheckResult"]
        Contracts["Repository interfaces<br/>Checklist · Check · History · Onboarding"]
    end

    subgraph Data["data/ · data layer"]
        direction LR
        Repos["*RepositoryImpl"]
        Services["Services<br/>Preferences · CheckAi (LiteRT) · YoloDecoder<br/>Camera · PhotoStorage · Notification"]
        Repos --> Services
    end

    Blocs --> Contracts
    Repos -. implements .-> Contracts
    Services --> Platform[("shared_preferences · camera<br/>flutter_litert · local notifications")]
    Root["app_module.dart<br/>composition root (GetIt + GoRouter)"] -. wires .-> UI
    Root -. wires .-> Data
```

### Photo check flow

1. `CheckPage` takes the photo and sends `CheckEvent.captureRequested(path)`.
2. `CheckBloc` re-validates the time window, saves the photo (`PhotoStorage`) and calls `CheckRepository.performCheck`.
3. `CheckAiServiceImpl` letterboxes the image to 416×416 at **4 scales** (1.0, 0.7, 0.5, 0.35) in a `compute` isolate, runs the model in an `IsolateInterpreter` and stops at the first scale where the target class reaches the threshold (default **0.30**, IoU **0.45**, both overridable with `--dart-define`).
4. Detected → `markRegistered` + history entry → `confirmed`. Not detected → `missing`, where the user can retry or confirm manually.

### Decisions

| Decision | Why |
|---|---|
| On-device inference (YOLO-World on LiteRT) instead of a cloud API | The photo is of the inside of the user's home: it never leaves the phone, works offline and has no per-request cost. |
| Open-vocabulary model exported with 22 fixed classes | Lets the app offer everyday objects (stove, door, medication…) that classic COCO models do not cover, while keeping a small closed list the UI can show. |
| Multi-scale inference with early exit | Objects photographed up close fill the frame; smaller scales improve recall for these shots, and stopping at the first hit keeps the common case fast. |
| Manual confirmation as a fallback, recorded separately | The model is an aid, not a gatekeeper: a false negative should never prevent the user from registering, but the history stays honest (✓ vs ✎). |
| ±1 h registration window | Ensures the record reflects a real check at the moment it matters, not a box ticked hours earlier. |
| BLoC + freezed for every event and state | Sealed unions with `when`/`maybeMap` make every screen state explicit (`loading`, `ready`, `processing`, `confirmed`, `missing`, `unavailable`, `error`) and testable. |
| Repository interfaces in `domain/`, implementations in `data/` | BLoCs depend on contracts; tests use fakes instead of mocks, and storage can be swapped without touching the UI. |
| `shared_preferences` with JSON-serialized entities | Small, local-only data set; no backend or database needed for an MVP. |
| GetIt only to wire dependencies, BLoCs created in route builders | One composition root (`app_module.dart`); each route gets its own BLoC instance via `BlocProvider`. |
| `go_router` with a redirect for onboarding | Centralizes "first launch" logic and preserves the target route (`?from=`) for deep links coming from notifications. |

### Folder structure

```
app/
├── assets/models/            # yoloworld.tflite + labels.txt
├── lib/
│   ├── main.dart             # bootstrap: orientation, DI, notification payload, router
│   ├── app_module.dart       # composition root: GetIt + GoRouter
│   ├── app_widget.dart       # MaterialApp.router + theme
│   ├── domain/
│   │   ├── entities/         # ChecklistItem, DayTime, HistoryEntry, CheckResult, MonitoredObject
│   │   └── repositories/     # abstract contracts
│   ├── data/
│   │   ├── repositories/     # *RepositoryImpl
│   │   └── services/         # preferences, camera, photo storage, notifications, AI, YOLO decoder
│   └── presenter/
│       ├── welcome/
│       ├── checklist/        # list + form (bloc/, pages/, widgets/)
│       ├── check/            # photo check
│       ├── history/          # monthly calendar
│       └── shared/           # colors, theme, shared widgets
└── test/
    ├── fakes/                # fakes for the repository/service interfaces
    └── *_test.dart
```

## Stack

| Area | Packages |
|---|---|
| UI & navigation | Flutter (Material 3), `go_router`, `google_fonts` (Inter + Fraunces) |
| State | `flutter_bloc`, `bloc`, `freezed`, `json_serializable` |
| Dependency injection | `get_it` |
| On-device AI | `flutter_litert`, `image` |
| Device | `camera`, `path_provider`, `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Persistence | `shared_preferences` |
| Formatting | `intl` |
| Quality | `flutter_lints`, `build_runner` |

## Quality

- **`flutter analyze --fatal-infos`: no issues**, with `flutter_lints` plus `use_build_context_synchronously`, `prefer_const_constructors`, `prefer_single_quotes`, `unnecessary_this` and `discarded_futures`.
- **24 tests passing** (`flutter test`), all using fakes of the domain interfaces:

| Suite | Tests | Covers |
|---|---|---|
| `check_bloc_test.dart` | 4 | automatic detection, `missing` state, manual confirmation, error with no pending check |
| `check_page_manual_confirmation_test.dart` | 1 | widget: from `missing` to `confirmed` through the manual button |
| `widget_test.dart` | 4 | onboarding, navigation, deep link preserved after welcome, creating an item |
| `yolo_decoder_test.dart` | 6 | confidence filter, NMS, custom threshold, unexpected output size, top candidates |
| `monitored_object_mapping_test.dart` | 4 | the 22 classes match `labels.txt` and the model's index order |
| `notification_navigation_test.dart` | 5 | notification payload → check route (empty, blank and encoded IDs) |

## Getting started

Requirements: Flutter **3.47** (Dart 3.13), Android SDK (minSdk 26) or Xcode.

```bash
cd app
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # only if you change freezed/json models
flutter run
```

The model must be at `app/assets/models/yoloworld.tflite` (≈25 MB) next to `labels.txt`. Detection thresholds can be tuned at build time:

```bash
flutter run --dart-define=AI_CONF_THRESHOLD=0.35 --dart-define=AI_IOU_THRESHOLD=0.5
```

Tests and static analysis:

```bash
flutter analyze --fatal-infos
flutter test
```

## Next steps

- First defense layer for the on-device model, with its bypass documented (see [Security research](#security-research-model-stealing)).
- Material localization (`flutter_localizations`) so system widgets such as the time picker use Portuguese and the 24-hour clock.
- Undo/confirmation also when deleting from the action menu (today only swipe-to-delete asks for confirmation).
- Move the remaining `GetIt` lookups out of widgets (`WelcomePage`, `HistoryPage`, `CheckPage`) and into route builders.
- Show the saved photo in the monthly history.
- Production identity: application ID, app icon, release signing and a CI pipeline (analyze + test + build).

## Author

**Charllys Eduardo Omena Oliveira** · [GitHub @CharllysOmena](https://github.com/CharllysOmena)
