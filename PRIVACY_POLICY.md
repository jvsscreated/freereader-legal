# Privacy Policy — FreeReader

**Application:** FreeReader (`com.goodenoughtools.docreader.free`)
**Last updated:** 2026-05-18

---

## 1. Who We Are

FreeReader is an offline document reader and text-to-speech application developed by **Good Enough Tools**.
Contact: goodenoughtools@gmail.com

---

## 2. What Information the App Handles On-Device

FreeReader has no internet connection. The app declares no `android.permission.INTERNET`; it cannot make network calls. All document processing — parsing, text-to-speech, reading-position tracking — runs entirely on your device.

The following information is stored in the app's private database (`databases/docreader.db`) and app-private file storage under `files/`:

**Document files** — Imported document bytes are written to `files/library/<sha256>.<ext>` (app-private, mode 0700). Only you can access this storage.

**Parsed document content** — The app extracts text from your documents (PDF via PdfBox-Android, EPUB via Readium, DOCX via a built-in parser, TXT/Markdown directly). The parsed sentence-level text is stored in the local database so the TTS engine can read without re-parsing on every open.

**Document metadata** — Title, author (from file metadata), format, file size in bytes, total character count, import date, last-read timestamp, and a SHA-256 content fingerprint of the imported bytes (used to deduplicate imports and re-link the document after a device restore).

**Source file path** — The Storage Access Framework URI (`content://...`) used to import each document is retained so the app can re-link the file after a device restore.

**Reading positions** — Section, paragraph, sentence index, and character offset — one record per document, updated as you read.

**Annotations** — If you create highlights or bookmarks: the text range, annotation type, color, and any note or label you write. The first 200 characters of the highlighted passage are also stored as a recovery anchor.

**App preferences** — Playback speed, selected TTS voice, and the last file-picker folder you opened, stored in a local DataStore preferences file (`files/datastore/user_preferences.preferences_pb`).

---

## 3. Where Your Data Goes

**Nowhere off your device — with one OS-level exception.**

Android's built-in Auto Backup feature periodically copies the app's database and preferences file to **your own Google Drive account**. The app does not initiate this; Android does it automatically on your behalf (typically when your device is charging and on Wi-Fi). The backup includes:

- All parsed document text and metadata
- Reading positions and annotations
- App preferences (playback speed, voice, last picker URI)

The backup **does not** include the original imported document files (`files/library/`) or the TTS model files (`files/tts/`); these are excluded by the app's backup configuration because of their size.

This data is transmitted by Android to your Google Drive under your own Google account. The developer has no access to it. It is not shared with any third party.

To opt out, disable Auto Backup for FreeReader in your device's Google account settings (Google → Backup → App data).

**Manual backup (in-app):** The Library screen includes a Backup / Restore option that exports your full library — database, preferences, and original document files — into a single `.zip` file that you save to a location of your choosing. This backup goes wherever you direct it; the app does not upload it anywhere.

---

## 4. Permissions

| Permission | Why |
|---|---|
| `FOREGROUND_SERVICE` | Keeps TTS playback running when the app is in the background |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Required subtype for audio-playback foreground services on Android 14+ |
| `POST_NOTIFICATIONS` | Displays the TTS playback notification and media controls in the status bar |

The app uses Android's Storage Access Framework (SAF) to let you select documents. This requires no storage permission; you explicitly grant access to each file through the system file picker.

---

## 5. Third-Party SDKs

All SDKs listed below run entirely on-device and make no network calls.

| SDK | Purpose | Makes network calls? |
|---|---|---|
| Readium 3.x | EPUB parsing and layout | No |
| PdfBox-Android | PDF text extraction | No |
| sherpa-onnx (Piper VITS) | On-device text-to-speech (bundled model) | No |
| Hilt / Dagger | Dependency injection | No |
| Room (SQLite) | Local database | No |
| DataStore | Local preferences | No |
| Timber | Debug-only logging; silent in release builds | No |
| kotlinx.coroutines / kotlinx.serialization | Async operations and JSON encoding | No |

**Firebase note:** Firebase libraries (Authentication, Firestore, Cloud Storage) are listed in the project's dependency file for a planned future cloud-sync feature that is **not present in this version**. No Firebase service is initialized; no data is transmitted to Firebase or Google's Firebase infrastructure.

---

## 6. Children's Privacy

FreeReader is not directed at children under 13 and does not target the children's audience. The app does not knowingly handle any data from children. Because the app does not collect personal information from users directly — document content stays on your device unless backed up by Android's Auto Backup to your own Google account — there is no special child-data processing to disclose.

---

## 7. Your Rights

**Delete your data.** Swipe a row in the Library screen and confirm to remove a document; the row vanishes immediately from the library view. Re-importing the same file restores its annotations and reading position. Soft-deleted records currently remain in the on-device database until you uninstall the app — a scheduled purge for soft-deleted rows is planned for a future version. To remove everything on the device immediately, uninstall the app: this clears all app-private storage instantly. You can also delete the app's Auto Backup snapshot from Google Drive (Google Drive → Storage → Backups).

**Export your data.** Library → Backup creates a `.zip` containing your full library, annotations, and reading positions. You control where the file is saved.

**Remove on-device data entirely.** Uninstalling the app removes all app-private files and the local database. This does not automatically delete the Auto Backup copy in your Google Drive; you must delete that separately.

---

## 8. Changes to This Policy

If a future version of the app changes how data is handled (for example, when cloud sync is introduced), this policy will be updated and the "last updated" date above will change. Continued use of the app after an update constitutes acceptance of the revised policy.

---

## 9. Contact

Questions about this policy: goodenoughtools@gmail.com
