# ROK AI Manager V6.3.0 — Android source project

A local-first Rise of Kingdoms account companion for Android.

## V6.1.0 updates
- Adds a cross-account resource transfer ledger for Food, Wood, Stone and Gold.
- Records sender, receiver, amount, timestamp and optional note; supports deletion of mistaken entries.
- Account deletion also removes transfer records involving that account.
- Backup format version 2 includes transfer history and remains able to import version 1 backups.
- Room database migration 1→2 adds the transfer ledger without deleting existing accounts or progress.
- Version updated to 6.1.0 (versionCode 10).

## V6.0.0 updates
- Dashboard includes total recorded resources and power across all saved accounts.
- Main/Farm filters and account/kingdom search.
- City Hall target progress indicator on each account card.
- OCR parser recognizes plain values and K/M/B abbreviations, including common decimal separators.
- OCR results can be applied to a chosen account; only detected fields are changed and user confirmation is required.
- Android version updated to 6.0.0 (versionCode 9).

## Implemented
- Up to 10 Main/Farm account profiles with local Room database storage.
- Add/edit/delete accounts and clean up all account-linked records on deletion.
- City Hall, target CH, power, resources, kingdom and notes.
- Offline rule-based account recommendations.
- Resource shortage and daily gathering calculator.
- Screenshot picker and on-device ML Kit OCR with manual verification and optional apply-to-account flow.
- Progress snapshots with chronological history, power trend chart and power delta.
- Commander manager per account: add, edit, delete, level, stars, role/specialization and notes.
- Goal manager per account: create, edit, delete, progress values, completion status and progress bar.
- Versioned JSON backup/restore for accounts, progress, commander notes and goals.
- Backup restore validates data and confirms before replacing the local dataset.
- Supabase schema and documentation are included, but authenticated cloud sync is not connected to the app UI.

## V6.1.0 limitations
- Transfer entries are manual records only. The app does not send resources, access the game, or verify in-game delivery.
- This is still a local-first single-device manager; multi-device cloud synchronization and shared alliance access are not implemented.

## V6.0.0 limitations
- OCR is heuristic text extraction. It can misread icons, numbers, separators or labels; always compare with the game before relying on an applied value.
- Aggregated resources are sums of manually recorded account values, not live game inventory.

## Not included / limitations
- This source package does not contain a compiled APK. Android SDK/Gradle build tools are not available in the current workspace, so the app has not been compiled here.
- No generative LLM weights are bundled. Current recommendations are deterministic offline rules, not generative AI or live game data.
- The app does not log into the game, inspect process memory, automate taps/farming, or interact with game servers.

## Build APK
1. Open this folder in Android Studio with JDK 17 and Android SDK 35 installed.
2. Wait for Gradle Sync.
3. Run `gradle --no-daemon :app:assembleDebug` or use Build > Build APK(s).
4. APK output: `app/build/outputs/apk/debug/app-debug.apk`.
5. GitHub Actions can build the debug APK when manually dispatched or when code is pushed to `main`.

## Data safety
- Use **Backup JSON** to export a portable copy using Android's document picker.
- Use **Pulihkan JSON** to select a previous backup. Restore replaces all local records after validation and confirmation.
- Keep backup files somewhere safe. Do not store passwords, recovery codes, payment information or game login credentials in account notes.
- Database filename remains `rok_manager_v4.db` to retain compatibility with existing V4 installations. The Room schema currently includes accounts, progress, commanders and goals.


## V6.2.0 Power Center
- Ringkasan total Power seluruh akun, dipisahkan Main dan Farm.
- Analisis perubahan Power antar-snapshot dan rata-rata power/hari bila jarak snapshot lebih dari 0 hari.
- Semua analisis berjalan lokal dari data yang dicatat pengguna.


## V6.3.0
- Checklist tugas per akun: Gathering, Upgrade, Training, Healing, Event, dan Lainnya.
- Periode tugas Harian atau Mingguan, dengan status selesai/belum selesai.
- Tugas ikut backup JSON format v3; backup v1/v2 tetap dapat dipulihkan.
- Database Room migrasi 2 ke 3 tanpa menghapus data akun sebelumnya.


## Package layout note
The Android `app/` module is located at the project root alongside `settings.gradle.kts`; do not place the app module inside a nested ZIP.
