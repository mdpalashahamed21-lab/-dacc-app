DACC INSTALLABLE PWA — IMPORTANT
=================================

This package is prepared so Chrome can offer "Install app" / "Add to Home screen".
It must be uploaded to an HTTPS website first. Opening index.html as a local
content:// file will NOT show the install option.

HOW TO USE
1. Extract this ZIP.
2. Upload the CONTENTS of this folder (index.html, manifest.json, sw.js) to a
   static website host that provides HTTPS.
3. Open the resulting https:// address in Chrome on Android.
4. Wait a few seconds, then open Chrome ⋮. Choose "Install app" or
   "Add to Home screen" if offered.

DATA WARNING
- This starter saves data in localStorage on one browser/device only.
- It does NOT yet sync data to other phones and is NOT a cloud database.
- Do not enter sensitive student information until secure admin login,
  database rules, backups, and privacy arrangements are configured.
- The attendance module supports Present / Absent / Late and saves one record
  per class/date (saving again updates that class/date record).

This ZIP is not an APK and is not yet a published live website.
