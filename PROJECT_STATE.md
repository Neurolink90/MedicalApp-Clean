# Daysman — PROJECT STATE
# Claude Code loads this through CLAUDE.md at the start of every session.
# Update it at the end of every session that changes the project.

---

## Last Updated
Date: December 11, 2026
Updated by: Claude Code. This rewrite was checked against the code and git history
up to commit a87e7d1 (Sept 24, 2026). Nothing was built or run on a device for it.

---

## Stack
- App:          Flutter (PRIMARY TARGET = Android mobile)
- Brand:        Daysman (formerly MediRecords Pro), teal theme in lib/main.dart
- Auth:         Firebase Authentication (Email/Password)
- Database:     Firestore
- Storage:      Firebase Storage (backend-only access through the Admin SDK)
- Push:         Firebase Cloud Messaging
- Backend:      FastAPI (Python 3.12), `main.py` at the repo root, on Render
- Backend URL:  https://api.daysman.health  (the old daysman-api.onrender.com URLs are retired)
- Payments:     Stripe subscriptions (live), Lightning checkout (app side only, see Open Issues)
- Package name: com.daysman.health
- Test account: zach2@example.com

---

## 🔒 LOCKED FILES — DO NOT MODIFY WITHOUT REVIEW
  lib/main.dart                                — Firebase init via firebase_options.dart, Daysman theme
  lib/login_screen.dart                        — Firebase Auth, entrance animation, FCM static call
  lib/add_patient_screen.dart                  — Firebase Auth registration, Firestore profile
  lib/medical_records_screen.dart              — dashboard, drawer, paywall / upgrade banner
  lib/fcm_token_service.dart                   — NO dart:js, static methods, at lib/ ROOT
  lib/screens/document_list_screen.dart        — upload, list, QR share, authenticated download
  lib/screens/audit_log_screen.dart            — direct Firestore read, color-coded
  lib/screens/medication_tracker_screen.dart   — medication CRUD + local notifications
  lib/services/biometric_service.dart          — local_auth, Daysman branding
  main.py                                      — FastAPI backend, Firebase-auth on all data routes
  android/app/build.gradle.kts                 — namespace com.daysman.health, desugaring, minSdk
  android/app/src/main/kotlin/com/daysman/health/MainActivity.kt — FlutterFragmentActivity (needed for biometrics)
  firestore.rules                              — owner-only access, paywall fields backend-only
  storage.rules                                — backend-only Admin SDK lockdown
  firebase.json                                — Android-only FlutterFire config + rules

---

## Where Things Stand
Phases 1–4 are built. The work left is device testing, the Lightning backend,
and launch prep (Phase 5).

### Built and in the code
  ✅  Login / registration (Firebase Auth) with an animated login screen
  ✅  Dashboard with dynamic greeting, drawer, and an upgrade banner for free users
  ✅  Documents: upload, list, QR share (signed URL), authenticated download
  ✅  Audit log screen (Firestore, immutable entries)
  ✅  Medication tracker: CRUD, pause, daily reminders, audit entries
  ✅  Appointment calendar (lib/screens/appointment_calendar_screen.dart)
  ✅  Emergency QR profile (lib/screens/emergency_qr_screen.dart)
  ✅  Biometric lock (lib/services/biometric_service.dart)
  ✅  PDF service (lib/screens/pdf_service.dart)
  ✅  Stripe subscription: /create-checkout-session, /stripe-webhook,
      /payment-success and /payment-cancelled pages
  ✅  Paywall: subscription_tier "free" / "personal" on the patient doc, writable
      only by the backend (enforced in firestore.rules)
  ✅  Android App Links: /.well-known/assetlinks.json served by the backend
  ✅  Native splash screen (flutter_native_splash)
  ✅  Daysman rebrand and package rename to com.daysman.health
  ✅  Security: /debug/* endpoints removed; Firebase ID-token auth on /patients/{email},
      /profile, documents, register-token, audit-logs and checkout; the unauthenticated
      list-all /patients route was removed

### Not yet confirmed (check these)
  [ ] Whether the current firestore.rules and storage.rules are deployed
      (`firebase deploy --only firestore:rules,storage`)
  [ ] Full app tested on a physical Android device
  [ ] FCM push notifications received on a physical device
  [ ] Medication reminders fire on a physical device
  [ ] Stripe checkout tested end to end, including the webhook flipping subscription_tier
  [ ] Whether UptimeRobot (or similar) keeps the Render backend warm

---

## ⚠️ Open Issues
1. **The Lightning checkout has no backend.** lib/screens/lightning_checkout_screen.dart
   POSTs to https://api.daysman.health/create-lightning-invoice, but main.py has no
   such route, so the request will fail. Either add the endpoint (Strike API invoice
   plus a webhook that sets subscription_tier) or hide the Lightning option until it exists.
2. **Free-tier limits.** The business model says Free = 5 documents, 3 medications,
   no QR sharing. Check that the app and backend enforce these limits, not only the
   upgrade banner.
3. **README.md** is still the default Flutter template text.

---

## ✅ Resolved Bugs — DO NOT REOPEN
1–32. Earlier entries (Phases 1–3), all resolved.
33. Checkout 404: medical_records_screen.dart pointed at stale daysman-api.onrender.com.
    It is standardized to api.daysman.health now (Aug 30).
34. Biometric prompt failed on Android. Fixed by making MainActivity a FlutterFragmentActivity (July 15).
35. Lightning wallet deep link did not open. Fixed with LaunchMode.externalApplication (Aug 7).
36. Biometric prompt showed "MediRecords Pro". It now shows Daysman branding (Aug 20).
37. Dashboard still used Material blue. Daysman teal is applied now (Aug 12).
38. Dead duplicate files (backend.py, old profile/api/patient/auth_service.dart,
    a stray "Patientscreen" file) were removed (Aug 6 – Sept 1).

---

## Next Tasks (Priority Order)
1. Decide what happens to Lightning: build /create-lightning-invoice or hide the option
2. Confirm the rules are deployed, then run a full physical-device test
   (login, upload, QR, medications, reminders, biometric, Stripe upgrade)
3. Check that the free-tier limits are enforced
4. Start the Phase 5 pre-flight items

---

## Firestore Schema
patients/{email}
  name, email, dob, status, created_at, fcm_token, last_updated,
  subscription_tier ("free" | "personal"), subscription_updated   ← backend-only fields

  patients/{email}/medications/{medId}
    name, dosage, frequency, times[], instructions, isActive, startDate
  patients/{email}/appointments/{appId}
  patients/{email}/emergency_profile/{docId}

documents/{auto-id}          ← immutable after create
  patient_email, filename, file_type, upload_date, storage_path

audit_logs/{auto-id}         ← IMMUTABLE
  timestamp, user, action, file, details
  action values include: UPLOAD_DOCUMENT | GENERATE_SHARE_QR | LOGIN | ACCOUNT_CREATED |
                         ADD_MEDICATION | EDIT_MEDICATION | DELETE_MEDICATION |
                         SUBSCRIPTION_UPGRADED

---

## Backend Routes (main.py)
  GET  /.well-known/assetlinks.json      Android App Links
  POST /create-checkout-session          Stripe subscription checkout
  POST /stripe-webhook                   sets / clears subscription_tier
  GET  /payment-success, /payment-cancelled
  POST /register-token, /update-fcm-token
  GET  /patients/{email}, /profile       auth required
  GET  /appointments
  POST /documents/upload
  GET  /documents, /documents/share, /documents/download
  GET  /audit-logs

---

## Business Model (Decided)
Free:      5 documents, no QR sharing, 3 medications max
Personal:  $9.99/month — unlimited docs, QR, audit trail, medication tracker
Family:    $19.99/month — 5 profiles (future)
Pro:       $49.99/month — clinic dashboard (future)
Payments:  Stripe (live) + Lightning Network (backend pending)

---

## Phase Checklist

### Phase 1 ✅ COMPLETE — core app, FastAPI backend, FCM
### Phase 2 ✅ COMPLETE — Firestore/Storage, documents, QR share, audit log
### Phase 3 ✅ BUILT — medications, calendar, emergency QR, biometric, debug endpoints removed
  [ ] Physical-device test of all Phase 3 features
### Phase 4 🔄 MOSTLY DONE — payments
  [x] Stripe checkout + webhook → subscription_tier
  [x] Paywall UI + tamper-proof rules
  [ ] Lightning invoice backend + webhook
  [ ] Free-tier limits enforced
### Phase 5 — Pre-Flight ❌ NOT STARTED
  [ ] HIPAA audit
  [ ] Firebase BAA signed with Google
  [ ] Healthcare attorney review (~$2–5K)
  [ ] Play Store submission prep (listing, privacy policy, signed release build)

### Later features
  [ ] AI personal health summary of uploaded PDFs
  [ ] Family accounts
  [ ] Provider portal (web)
  [ ] Wearables (Health Connect / Apple Health)
  [ ] Telemedicine, insurance card scanner
