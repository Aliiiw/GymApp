# ChiBezanimCoach

ChiBezanimCoach is an offline-first workout companion built with Kotlin Multiplatform and Compose Multiplatform.

## Current targets

- Android phone
- iPhone

Wear OS and watchOS companion apps will be introduced in dedicated feature branches after the mobile workout flow is approved.

## Project structure

- `androidApp`: Android application entry point
- `iosApp`: iOS application entry point
- `shared`: shared Compose UI and Kotlin Multiplatform code

Feature and core modules will be added incrementally when their first use case is approved.

## Build

Android:

```bash
./gradlew :androidApp:assembleDebug
```

iOS Simulator:

```bash
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64
```

Open `iosApp/iosApp.xcodeproj` in Xcode to run the iOS application.

## Workflow

Development rules and branch policy are documented in [CONTRIBUTING.md](CONTRIBUTING.md).
