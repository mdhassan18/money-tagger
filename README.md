# Money Tagger

A small web app for tagging every bank payment: what it was for, who it was for, and who owes whom.

- Reads Kotak (CSV), Equitas (Account Summary .xlsx) and ICICI (the .xls statement, as downloaded) statements.
- Works on a laptop and a phone, and can be installed as an app ("Add to Home screen"). Works offline.
- **This repository holds code only.** No statements, transactions or tags are ever stored here.
  - Your data lives on your own devices.
  - With sync turned on, it also lives in a hidden app folder of your own Google Drive. The app can only see its own file there.
- Optional AI help (Google Gemini, your own key). It only sends note text, or the shop names you tick. It never sends amounts, dates, account numbers or the names of family and friends.

The whole app is `index.html`. The offline helper is `sw.js`, and the install details are `manifest.webmanifest`.
