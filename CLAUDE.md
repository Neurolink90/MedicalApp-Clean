# Daysman (repo: MedicalApp-Clean)

Daysman is a personal medical-records app: patients upload documents, share them by
QR code, track medications, book appointments, and see an audit trail.
The repo started as "MediRecords Pro" and some files still use that name.
Android package: `com.daysman.health`.

## Project state

Read `PROJECT_STATE.md` at the start of every session. It holds the roadmap, phase
checklist, Firestore schema, resolved bugs (do not reopen them) and the current task.
At the end of a session, update its "Last Updated", "Active Task" and checklist
sections to match what was done.

If `PROJECT_STATE.md` disagrees with the code, trust the code and fix the notes.

## Stack

- **App:** Flutter (Dart). The primary target is Android. Entry point is `lib/main.dart`.
- **Auth / data:** Firebase Auth (email and password), Firestore, Firebase Storage,
  FCM push notifications.
- **Backend:** FastAPI (Python 3.12) in `main.py` at the repo root (not Flask, no SQLite),
  deployed on Render from `main`. URL: https://api.daysman.health. It uses the Firebase Admin SDK and Stripe.
- **Rules:** `firestore.rules` and `storage.rules`, configured in `firebase.json`.

## Commands

```bash
# Flutter app
flutter pub get
flutter analyze
flutter test
flutter run -d emulator-5554

# Backend
pip install -r requirements.txt
uvicorn main:app --reload          # local server on http://127.0.0.1:8000

# Firebase rules (deploys to the live project, so ask first)
firebase deploy --only firestore:rules
firebase deploy --only storage
```

## Layout

- `lib/`: login, add-patient, dashboard (`medical_records_screen.dart`), FCM service
- `lib/screens/`: documents, audit log, medications, appointments, emergency QR,
  Lightning checkout, PDF service
- `lib/services/`: biometric lock
- `main.py`: API routes (documents, share, audit logs, appointments, FCM tokens,
  Stripe checkout and webhook, payment result pages, Android App Links `assetlinks.json`)
- `android/`: Android project (`android/app/build.gradle.kts`)
- `web/`, `assets/`, `test/`: web shell, static assets, Flutter tests

## Rules

1. **Locked files.** Do not modify the files listed under "LOCKED FILES" in
   `PROJECT_STATE.md` unless the user asks for that change. Explain the change first.
2. **Health data.** This app stores medical records. Never log, print or commit
   personal or health data, tokens, Firebase service-account keys or Stripe secrets.
   Keep `audit_logs` write-only and immutable. Every new action that touches records
   should write an audit log entry, following the existing `ACTION_NAME` style.
3. **Security rules.** Any new Firestore collection or subcollection needs a matching
   rule in `firestore.rules`. Tell the user the rules must be redeployed.
4. **Deploys.** Pushing to `main` deploys the backend to Render. Work on a branch and
   let the user merge it.
5. **Flutter style.** Use `setState` for local UI state and `async`/`await` or
   `FutureBuilder` for calls. Do not use `dart:js` (it breaks the Android build).
   Keep the Daysman teal theme from `lib/main.dart`.
