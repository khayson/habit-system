# Habit System

**An offline-first habit tracker that treats a missed day as a pause, not a failure.**

[![CI](https://github.com/khayson/habit-system/actions/workflows/ci.yml/badge.svg)](https://github.com/khayson/habit-system/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/khayson/habit-system)](https://github.com/khayson/habit-system/releases/latest)

A Flutter app for Android with a Laravel API. You can log habits with no connection; the app syncs when it's back online.

**[Download the Android app](https://github.com/khayson/habit-system/releases/latest)**. Most phones need the `arm64-v8a` file. SHA-256 checksums are in the release notes.

## What it does

- **Track your way:** simple check-offs, amounts and timed habits, on the schedule you choose.
- **Work offline:** every screen reads from the phone. Changes wait in a queue you can see, and conflicts can be reviewed.
- **See progress:** history, insights, streaks, XP and levels, with freezes to protect a streak.
- **Get reminders** you opt into.
- **Own your data:** export it or delete your account from the app.

There are no public profiles, leaderboards, random rewards or guilt messages.

## How it's built

| Part | Technology |
|---|---|
| `api/` | PHP 8.4, Laravel 13, Sanctum, PostgreSQL |
| `app/` | Flutter 3.47, Drift (SQLite), Provider, go_router |
| `contract-fixtures/` | Golden JSON that both the PHP and Dart tests must satisfy |

Some of the design decisions behind it:

- Repeating a sync request can't apply the same change twice.
- XP, streaks and freezes come from append-only ledgers, so balances can always be rebuilt.
- The server decides which day a habit belongs to, using the user's timezone history.
- The app writes each change and its sync-queue entry in one local transaction.

## Run it locally

You need PHP 8.4 with `pdo_pgsql`, Composer, PostgreSQL 16 or later, and Flutter 3.47. The helper scripts are for PowerShell.

```powershell
scripts\db-up.ps1
scripts\api-setup.ps1     # first time only
scripts\api-serve.ps1     # http://127.0.0.1:8000/api/v1/health
```

Then start an Android emulator and run the app:

```powershell
cd app
flutter run
```

[docs/DEV_SETUP.md](docs/DEV_SETUP.md) covers setup in full, including running without Docker.

## Tests

With PostgreSQL running, this does the formatting, static analysis and test steps for both the API and the app:

```powershell
scripts\check.ps1
```

## Docs

- [Build plan](docs/BUILD_PLAN.md)
- [Expansion plan](docs/EXPANSION_PLAN.md)
- [API error codes](docs/api-error-codes.md)
- [Deployment](docs/DEPLOY.md)

Built by Khay Studios.
