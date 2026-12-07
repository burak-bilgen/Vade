# Vade

An iOS app for keeping track of what you owe and what you are owed, in lira, dollars, euros or physical gold. It works offline and syncs through your private iCloud database, with no server of its own.

## Features

- TRY, USD, EUR and gold (gram, quarter, half, full, Republic)
- Exchange rates from the Central Bank of Turkey, cached for offline use
- Payment history, due-date reminders and an append-only audit trail
- Face ID / Touch ID lock
- CSV and PDF export, home screen widget
- Turkish and English

## Screenshots

### Onboarding

Welcome flow that introduces the app, explains tracking, currencies, and iCloud sync across 4 screens.

<p align="center">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/onboarding1.png" width="180" alt="Onboarding 1">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/onboarding2.png" width="180" alt="Onboarding 2">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/onboarding3.png" width="180" alt="Onboarding 3">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/onboarding4.png" width="180" alt="Onboarding 4">
</p>

### Dashboard

Total balances, recent activity, and a Quick Add sheet for fast transaction entry.

<p align="center">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/dashboard.png" width="200" alt="Dashboard">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/quickAdd.png" width="200" alt="Quick Add">
</p>

### People

Track debts per person with full history, payment plans, and contact integration.

<p align="center">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/people.png" width="200" alt="People List">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/addPerson.png" width="200" alt="Add Person">
</p>

### Analytics

Charts, live exchange rates, and a debt payoff assistant that tells you who to pay first.

<p align="center">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/statistics.png" width="200" alt="Statistics">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/exchangeRates.png" width="200" alt="Exchange Rates">
</p>

### Settings

Data management, export, language switching, and privacy controls.

<p align="center">
  <img src="https://github.com/burak-bilgen/Vade/blob/main/screenshots/settings.png" width="200" alt="Settings">
</p>

## Architecture

Swift 6 and SwiftUI, with SwiftData for storage and CloudKit for sync. The code is split into Swift packages so domain logic has no UI or persistence dependencies:

| Package | Role |
|---|---|
| `Domain` | Models, calculations, protocols |
| `Data` | SwiftData repositories and CloudKit |
| `Networking` | Exchange rates |
| `DesignSystem` | Shared components and tokens |
| `Core`, `Observability` | Utilities, security, logging |
| `Feature*` | Dashboard, debt detail, onboarding, settings, widget |

Tests use Swift Testing.

## Running it

Requires Xcode 16 or later and iOS 18.

```bash
brew install tuist
```

```bash
tuist generate
```

```bash
open Vade.xcworkspace
```

## License

All rights reserved.
