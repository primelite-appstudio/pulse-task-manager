# Privacy Policy — Pulse Task Manager

**Last updated:** December 29, 2026

Pulse Task Manager ("the App") is developed by PrimeLite AppStudio with a strict **offline-first, privacy-first** design.

## 1. Data Collection & Network Access
- The App **does not declare the `INTERNET` permission** and cannot transmit data over the network.
- We do **not** collect, store, sell, or share personal information, usage telemetry, analytics, or crash reports.
- The App contains **no ads** and **no third-party tracking SDKs**.

## 2. Permissions Used (Processed Locally On-Device)
- **`QUERY_ALL_PACKAGES`**: Used solely to display installed user and system apps inside the Processes / Apps list and show status badges (`Protected`, `Stopped`, `Frozen`).
- **`PACKAGE_USAGE_STATS` (Usage Access — Optional)**: Used locally to display last-run timestamps, foreground time, and per-app foreground battery estimates.
- **`FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` (Optional)**: Used only when enabled by the user in Settings (**Background Battery Monitor**) to sample battery current, voltage, temperature, and charge sessions continuously.
- **`POST_NOTIFICATIONS` (Optional)**: Used for the ongoing battery monitor notification and the optional **Full Charge Alert (100%)** notification.
- **`RECEIVE_BOOT_COMPLETED` (Optional)**: Used only when both **Background Battery Monitor** and **Auto-start on Boot** are enabled.
- **Shizuku (Optional, user-installed)**: When explicitly authorized by the user, unlocks shell-level CPU/RAM metrics, `dumpsys batterystats`, `am force-stop`, `pm suspend`, and `cmd appops` controls.

## 3. Data Sharing (User-Initiated Only)
The **Export diagnostics** button in Settings generates a plain-text report on your device and opens the Android share sheet **only when you explicitly tap it and confirm the warning**.

## 4. Data Retention & Deletion
All settings and session metrics stay locally inside the App's private storage (`allowBackup="false"`). Uninstalling the App or clearing its storage permanently deletes all local data.

## 5. Contact
For privacy questions or support, please contact: *(email to be added upon confirmation)*
