# ShareBox — v1.1

Share anything to one private library on your phone: photos, PDFs,
files, links and text from any app — auto-categorised, searchable
by the words *inside* photos and PDFs (English + Bengali OCR),
with reminders, a PIN/fingerprint-protected Vault, and local
ZIP backup. **Fully local-first: no account, no server, no
Firebase.** The only network uses are the update check, link
previews for links you save, and ads (free tier).

- Package: `com.shagor.sharebox` · versionCode 2 · versionName 1.1
- minSdk 26 (Android 8+) · targetSdk 34
- Signing: in-project `debug.keystore` (CN=ShareBox,
  SHA-256 `034a3157…c4e4`) — keep this keystore safe; every future
  update must be signed with it.
- Design: the approved GLASS identity — deep indigo, violet→pink
  gradients, glass cards, floating glass tab bar with raised +
  button, gradient category tiles. UI language: **English only**
  (Bengali appears only as searchable document content via OCR).

## Features

**Save**
- Share intent (SEND + SEND_MULTIPLE) for images, PDFs, any file,
  links and text from WhatsApp / Messenger / Facebook / browser /
  gallery — plus in-app Add: Files, Photos, Camera, Quick Note,
  Add Link.
- Shared files are **copied into app storage** (never just a URI),
  so they survive the original being deleted.
- Save sheet (sample 2): name, category chips, tags, note,
  reminder, duplicate warning — then a toast; the app need not open.
- Smart Link Preview: title, site name and thumbnail fetched once
  while online, then shown offline.

**Organise**
- Rule-based auto categories (Bills & Receipts, Documents, Photos,
  ID Cards, Screenshots, Links, Notes, Files, Important, Other) —
  file type + name keywords + link domain + screenshot detection.
  Correcting a category teaches a local rule for that pattern.
- Custom categories, tags, Collections (an item can be in several),
  Favorites, Pin, Archive, Recently Viewed.
- Trash: 30 days, restore, permanent delete only after a
  confirmation dialog; expired trash is purged automatically.

**Search & OCR (offline)**
- Name, tags, note, category, link fields **and OCR text**, with
  result snippets highlighting the match inside the photo/PDF.
- English: ML Kit bundled model. Bengali: Tesseract
  (Tesseract4Android 4.9.0, Tesseract 5.x) with tessdata_fast
  ben+eng data shipped in the APK — the same engine+data the owner
  verified at ~100% on printed Bengali (98.5–100% photo-sim).
- PDFs are indexed by rendering up to 8 pages and OCR-ing them;
  plain-text files are read directly.
- Filters: type chips, "Text in photo", favorites; date range is
  a Premium advanced filter.

**Reminders**
- Per item, local notifications via AlarmManager (exact when the
  system allows). One-time free; Daily/Weekly/Monthly are Premium.
- BOOT_COMPLETED receiver reschedules everything after a restart.

**Duplicates**
- SHA-256 content hash (streaming, background) — same content
  under a different name is caught at save time ("already in your
  library", with a save-anyway toggle) and in the Duplicate
  Finder. Bulk cleanup is Premium; single deletes are free.

**Viewer**
- Built-in: images (pinch zoom), PDFs (PdfRenderer pages), text
  and notes, link preview cards; other files get Open with… /
  Share out via a locked-down content provider.

**Security**
- App Lock: salted SHA-256 PIN (never stored in plain text) +
  optional fingerprint (framework BiometricPrompt). The Vault
  hides items from every list until the session is unlocked.
- Data stays on the phone. Optional backup password wraps the
  backup ZIP in AES-256-GCM (PBKDF2, 120k iterations).

**Backup / Restore**
- Export one ZIP (files + metadata.json) via the system file
  picker; restore on any phone; same-hash files are skipped.
- Premium: named backup profiles + daily auto-backup (03:30,
  newest 3 kept) to the app's Backups folder.

**Updates (owner's standard)**
- Visible Refresh button on Home + Settings "Check now"; auto
  checks on launch and on return to foreground after 5+ minutes.
- Dialog offers **Update now** (in-app download → system install)
  and **GitHub** (release page). Feed: `hosting/update.json`.

## Free vs Premium

| | Free | Premium |
|---|---|---|
| Save / organise / search / viewer / reminders (one-time) | ✓ | ✓ |
| Saved items | 500 | Unlimited |
| OCR indexing | English, 100 items | English + **Bengali**, unlimited |
| Ads | House banner slot on Home | None |
| Repeating reminders, bulk actions, bulk duplicate cleanup | — | ✓ |
| Advanced search filters (date range) | — | ✓ |
| Backup profiles + auto backup | — | ✓ |
| Accent themes | Default | All 4 |
| App Lock + Vault | ✓ (security is never paywalled) | ✓ |

Premium is sold offline: the buyer picks a plan (Monthly ৳99 /
3 Months ৳249 / Yearly ৳799 / Lifetime ৳1,499 — `PremiumConfig`),
pays by bKash/Nagad Send Money, sends the in-app summary (Device
code + TrxID + sender number) to the seller, and receives an
unlock code from `tools/gen_unlock_code.py`. The code is verified
100% offline (HMAC-SHA256, base32) and doubles as the Restore
Purchase code. When a pass expires, data is untouched — only
premium features switch off.

## Owner-editable constants

- `PremiumConfig.java` — prices + bKash/Nagad numbers (currently
  the placeholder `01XXXXXXXXX` — **replace before selling**).
- `AdsConfig.java` — AdMob TEST IDs in one place. See the honesty
  note in BUILD-NOTES: the AdMob SDK is not vendored in v1.0, so
  the banner slot shows the app's own Premium promo (same pattern
  as PDF Scanner Pro v1.0); premium removes it completely.
- `LicenseStore.FREE_ITEM_LIMIT` (500), `FREE_OCR_LIMIT` (100).
- `Updater.UPDATE_JSON_URL` — the GitHub raw update.json feed.

## Building

`./build-apk.sh` — no Gradle: aapt2 + javac + d8 via
`tools/build_apk.py` (the owner's proven pipeline, extended to
merge app assets). Dependencies vendored under `deps/`
(ML Kit text-recognition 16.0.1 bundled Latin set, Tesseract4
Android 4.9.0 via JitPack, transitive jars — see
`deps/manifest.json`). tessdata_fast ben+eng live in
`app/src/main/assets/tessdata/`. Output: `sharebox-v1.1.apk`
(ARM only: arm64-v8a + armeabi-v7a native libraries).

## JVM proofs (no device needed)

- `bash tools/test_license.sh` — app verifier ⇄ Python generator
  produce identical unlock codes; wrong codes rejected.
- TestCategorize — 14/14 everyday categorisation cases pass.
- TestAesBox — backup encryption round-trips; wrong password
  fails GCM authentication.
