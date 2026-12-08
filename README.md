# GreenTech Symposium — on-site check-in

Offline-first check-in web app for a one-day student event. Helpers search a
pre-loaded roster, mark arrivals, register walk-ins, and the Google Sheet stays
the single database. Built for 3–4 laptops/phones working at the same time over
unreliable venue Wi-Fi.

Live: https://cs627.github.io/greentech/
Database: Google Sheet (id in `deploy.json` → `sheet_id`)

## Why one file

`index.html` carries its own CSS and JS because the constraint is a venue with
unreliable Wi-Fi: one cached document plus one 1 KB service worker is the whole
offline story, with no build step to get wrong on the morning of the event.
Splitting it into modules would add requests to the critical path and a bundler
between an edit and a working door. The trade-off is a long file; the sections
are delimited by `/* ===== name ===== */` banners and every behaviour that
matters is documented in API_CONTRACT.md and DEPLOYMENT.md rather than inline.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app — HTML + CSS + JS in one file, no build step, no dependencies |
| `sw.js` | Service worker: caches the shell so a reload works with no network |
| `manifest.webmanifest` | "Add to Home Screen" metadata |
| `robots.txt` | `Disallow: /` — this page must never be indexed |
| `API_CONTRACT.md` | Server contract, error codes, queue + merge rules |
| `DEPLOYMENT.md` | Sheet setup, PIN, first-run authorization, adding stations |

Source of truth for the app is `/opt/data/greentech/draft/index.html`; the copy in
this repo is generated. Never hand-edit `index.html` here — edit the draft, then
rebuild.

## Build (fills in the live endpoint, then copies into the repo)

```bash
cd /opt/data/greentech
python3 build_site.py          # draft/index.html -> github/greentech/index.html
cd /opt/data/github/greentech && git add -A && git commit -m "..." && git push
```

`build_site.py` replaces two placeholders:

* `__EXEC_URL__` → the deployed Apps Script `/exec` URL, read from `deploy.json`
* `__VERSION__` → cache key for `sw.js`

Both are injected into `<meta name="gt-exec">` and the JS fallback literal.
A served file therefore never contains a placeholder — grep for `__EXEC_URL__`
returns 0 on a correct build.

## Local development

The Apps Script endpoint needs an owner-authorized Google account, which is not
what you want while developing.

```bash
cd /opt/data/greentech
python3 mock_server.py &        # serves draft/ on :8765 and /exec with an in-memory store
python3 -c "s=open('draft/index.html').read(); open('draft/_test.html','w').write(
  s.replace('__EXEC_URL__','http://127.0.0.1:8765/exec').replace('__VERSION__','dev'))"
open http://127.0.0.1:8765/_test.html   # PIN 4821
```

`mock_server.py` implements the same contract as `gas/Code.gs` (including the
duplicate-student rule and the 09:10 cut-off), reads `roster_master.csv`, and
appends walk-ins, so UI work needs no Google access at all.

## Backend

| Piece | Where |
| --- | --- |
| Apps Script source | `/opt/data/greentech/gas/Code.gs` |
| Provision (Sheet + script + deployment) | `provision.py` (idempotent, writes `deploy.json`) |
| Push code + repoint deployment | `python3 push.py gas` |
| Sheet schema patch (Payout tab, Config) | `python3 push.py sheet` |
| Roster import | `import_list.py` (PDF list), `import_form.py` (Google-Form xlsx) |
| Data hygiene | `normalise.py` (school names, phones, duplicate rows) |
| Duplicate report | `check_dupes.py` |

`push.py` is the only path that changes live behaviour: it uploads `Code.gs`,
creates a new version, **repoints the existing deployment** (a deployment is
pinned — uploading alone changes nothing), then reads the deployment back and
prints the version it found.

## Data flow

```
helper opens the app -> name + PIN -> taps Station 1 (lease claimed, shown to
every other station) -> taps 確認到達
      │  optimistic UI, item queued in localStorage
      ▼
POST /exec (text/plain, idempotency key = person id)
      │  Apps Script takes a script lock, checks the key, then appends one row
      ▼
Arrivals tab (append-only log = source of truth)
      │  every 20 s each station GETs the snapshot
      ▼
all stations converge; a student is credited to whoever wrote first
```

Nothing is ever overwritten: arrivals are an append-only log, so two stations
cannot corrupt each other's rows — the worst case is that the later one is told
"already checked in by X".
