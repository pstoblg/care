# Geschenke – development notes

Static PWA (no build step), same pattern as the Gym app. Repo `pstoblg/care`, GitHub Pages serves the loader `index.html` from branch `live`.

- `index.html`: loader. Fetches `app.js` + `app.css` of the newest `live` commit from raw.githubusercontent.com, stores them in localStorage
  (`geschenke.code`, previous in `geschenke.code.prev`) and runs them. On file:// or localhost it loads the local files (`?remote=1` tests GitHub).
- `app.js`: whole app. Storage key `geschenke.v1`; `defaultState()` + `migrate()` (keep data backwards compatible).
  - Model: `people[{id,name,birthday,note}]` (birthday `YYYY-MM-DD`, unknown year = `0000-MM-DD`; the contact picker was removed because the web gets no birthdays from contacts), `entries[{id,personId|null,year,date|null,occasion,kind,status,title,price,link,note,parts[]}]`
    (title '' = date reserved, nothing planned yet), `advents[{id,title,personId,year,date,slots[24]{text,done}}]`.
  - Views: `viewPeople` (people list only, next birthday via `nextBirthday()` always shown), `viewPerson` (birthday card), `viewCalendar` (current year: "Demnächst" = next 12 months by month via `calDays()`, past days of the year folded; other years: whole year), `viewIdeas`, `viewAdvent`, `viewMore`. Bottom sheets: `openEntry`, `openPersonForm`, `openAdventForm`, `openSlot`.
  - `parseNotes()` imports the Apple-Notes list format via `noteTree()` (indentation tree): flat (headings = people, bare date applies to following lines) or nested (person → date → gifts → parts), `Bisherig`, `Geteilt:`, `Aktivität:`, advent calendars (`XX.12.2026 Adventskalender` + `01: …`).
  - Dates are typed, never a native picker: `dateInput()`/`parseTyped()`/`readDate()` accept 11.2.2003, 11.02.03, 11022003, 11.2. (year optional for birthdays), validate real days, live hint below the field.
  - Face ID: WebAuthn platform passkey (`lockCreate`, `faceCheck`) + hashed fallback code. It is a UI lock, data in localStorage is not encrypted.
  - Backups: `icloudSave()` (clipboard → Shortcut), `exportFile()` (share sheet / download); both call `stampBackup()` (new `meta.backupToken`). `verifyBackup()`/`compareBackup()` check a picked data.json (token, every person/entry/advent by id + content, changes since). `restoreFrom()` keeps the device lock settings.
  - Gestures like the Gym app: pull down at the top (`ptr`, `ptrRefresh`: full page reload, the loader picks up new versions), drag sheets down to close (`sh`, `sheetEnd`).
  - `window.DEMO_NOTES` (design.html) = demo mode, nothing is persisted.
  - Must end with `window.__giftsBooted = true`.
- `sw.js`: offline cache for the shell; bump `VERSION` when shell files change.

## Rules
- No personal data in the repo (no real names, gifts, dates). `.gitignore` blocks `*.json`.
- Commit as `pstoblg <155739606+pstoblg@users.noreply.github.com>`. Deploy = push to `live`. Run `node --check app.js` before pushing.
