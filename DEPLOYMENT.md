# Deployment, authorization and PIN

## 1. What runs where

| Layer | Location | Notes |
| --- | --- | --- |
| App | GitHub Pages `cs627/greentech` → https://cs627.github.io/greentech/ | static, no server |
| API | Apps Script web app (`gas/Code.gs`) → `{EXEC_URL}` | execute as **owner**, access **anyone, even anonymous** |
| Database | Google Sheet (id in `deploy.json` → `sheet_id`) | tabs: `Roster`, `Arrivals`, `Config`, `Payout` |

The API has no login. The PIN in each request is the only gate, which is why the
roster is never published as CSV and the page is `noindex`.

## 2. First run — one-time authorization

An Apps Script web app runs with the owner's authority, so Google requires the
**owner** to grant the scopes once. Until that happens every request comes back
as an HTTP 403 HTML page, which the app reports as "連唔到資料庫".

1. Site owner opens `{EXEC_URL}?pin=<pin>` in a browser signed in as the account
   that owns the script (currently `dickson@firebean.net`).
2. Google shows "this app isn't verified" → **Advanced** → **Go to … (unsafe)**.
3. **Allow**.
4. Success looks like a page of raw JSON starting `{"ok":true,"data":{…}}`.

After this, every other station just opens the app and types the PIN. No further
authorization, on any device, ever.

To confirm from a shell:

```bash
curl -s -o /dev/null -w '%{http_code}\n' "{EXEC_URL}?pin=<pin>"
# 200 = authorized, 403 = still waiting for the owner's Allow
```

## 3. The PIN

* Stored in the Sheet, `Config!pin` (row `pin` / value `4821` by default).
  Change it there and it takes effect on the next request — no redeploy.
* Rule: 4–8 digits. The client refuses anything else before sending.
* Kept in `sessionStorage`, so a reload keeps the station working but closing the
  tab clears it.
* The server rate-limits to ~240 GETs and ~600 writes per minute (script-wide) to
  make brute-forcing 4 digits pointless.

Rotate it after the event by editing `Config!pin`.

## 4. Sheet tabs

| Tab | Written by | Contents |
| --- | --- | --- |
| `Roster` | `push_roster.py` | A id · B name · C name_en · D phone · E school · F group (`Tertiary`/`White`/`Yellow`/`Purple`) · G type (`Tertiary`/`Secondary`) · H arrived_at · I helper · J status · K company |
| `Arrivals` | the app (append-only) | A key · B person_id · C name · D school · E type · F group · G helper · H time_iso · I walkin · J phone · K void · L station · M company · N ontime |
| `Config` | humans | `event_name`, `pin`, `demo` (`Y`/`N`), `cutoff` (`HH:MM`, HK time), `late_note` |
| `Payout` | formulas | per recruiter: invited / arrived / on-time (billable) / late / unit fee / amount |
| `Stations` | the app (`station_claim` / `station_release`) | who is holding Station 1–4 right now: station / helper / device / last_seen |

`Arrivals` is the source of truth. `Roster` columns H–J are a convenience copy
written at check-in; deleting them does not lose data.

Money rule: a student counts for a recruiter only when `Arrivals!N = Y`
(arrived before `Config!cutoff`). Enter the agreed fee per head in
`Payout!F` and the payable total appears in `Payout!G`.

## 5. Stations on the day

1. Open https://cs627.github.io/greentech/ (add to home screen on a phone).
2. Type **your own name** and the PIN.
3. A grid of four fixed stations appears. Tap the one you are working at.
   Taken stations are greyed and cannot be tapped; a station whose device has
   sent no heartbeat for 3 minutes is released automatically.
4. Leave the tab open. The dot in the header is the only sync indicator:
   green = in sync, amber = writes waiting, red = offline right now.

The desk computers see the same four tiles in the right-hand pane, so anyone can
tell at a glance who is holding Station 1–4. `設定 → 轉換工作站` releases the
station and returns to the grid; the cached roster is kept.

Each station keeps its own cache; 3–4 stations can work the same queue with no
coordination. If the venue Wi-Fi dies, check-ins keep working and flush when it
comes back.

## 6. Adding a list

```bash
python3 import_list.py  <file.pdf> Univibes     # institution / name / phone layout
python3 import_form.py  <file.xlsx> Rainmaker   # Google-Form responses layout
python3 normalise.py                            # schools, phones, dedupe
python3 check_dupes.py                          # cross-company duplicate report
python3 push_roster.py                          # write Roster + set demo=N
```

Person ids are assigned per company (`UV001`, `RM001`, `YH001`) and never change,
so re-importing a corrected list does not break arrivals already logged.

## 7. Redeploying the API

```bash
python3 push.py gas     # upload Code.gs, new version, repoint the deployment, verify
```

Uploading alone changes nothing: a deployment is pinned to a version, and the
tool repoints it and reads the result back. Keep the same deployment so the
`{EXEC_URL}` (already baked into the app) stays valid.

## 8. Station leases

`Stations` is written by the app, never by hand.

| Column | Meaning |
| --- | --- |
| `station` | `Station 1` … `Station 4` |
| `helper` | the name that person typed at setup |
| `device` | random per-browser id that owns the lease |
| `last_seen` | last heartbeat (every 45 s while the tab is open) |

A claim from a different device is refused while `last_seen` is younger than
`STATION_TTL_SEC` (180 s, in `gas/Code.gs`). Clearing the `Stations` tab frees
every station immediately.

## 9. After the event

* Export: the app's own CSV button (per device), or `Arrivals` from the Sheet.
* Clear each device: 設定 → 清空本機資料 (personal data: names + phones).
* Archive the Sheet, then either keep `Config!pin` changed or take the deployment
  down (Apps Script → Deploy → remove) so the endpoint stops serving the roster.
