# API contract — GreenTech check-in

Server: one Apps Script web app (`gas/Code.gs`), deployed **execute as owner**,
access **anyone, even anonymous**. The PIN in the request body is the only
credential.

`{EXEC_URL}` is the deployed `/exec` URL (see `deploy.json` → `exec_url`).

## GET `{EXEC_URL}?pin=<pin>&t=<cachebuster>`

| Param | Required | Notes |
| --- | --- | --- |
| `pin` | yes | must equal `Config!pin`; otherwise `{ok:false,error:"PIN"}` |
| `t` | no | cache-buster (`Date.now()`); Apps Script caches otherwise |
| `callback` | no | if present the response is wrapped as `callback(json)` (JSONP) |

Response:

```json
{"ok": true, "data": {
  "roster": [{"i":"RM001","n":"陳寶瑜","e":"Chan Po Yu","p":"63921161",
              "s":"香港中文大學","g":"","t":"大學","c":"Rainmaker"}],
  "arr":    {"RM001": {"t":"2026-12-12T00:58:12.000Z","h":"Station 1 · Amy",
                       "st":"Station 1 · Amy","c":"Rainmaker","ot":"Y","w":false}},
  "walk":   [{"i":"WABC12","n":"陳大文","s":"香港樹仁大學","t":"大學","g":"",
              "at":"2026-12-12T01:02:00.000Z","h":"Station 2","c":"Walk-in"}],
  "perCompany": {"Rainmaker": {"arrived": 12, "ontime": 9, "late": 3}},
  "invited":    {"Rainmaker": 84, "Univibes": 50},
  "dupes":      [{"a":"RM010","b":"UV003","n":"陳大文","c1":"Rainmaker","c2":"Univibes"}],
  "cfg": {"name":"GreenTech Symposium","cutoff":"09:10","demo":"N"},
  "ts": "2026-12-12T01:02:03.000Z"
}}
```

| Field | Meaning |
| --- | --- |
| `roster[].i` | person id — stable, the check-in key. Never reuse |
| `roster[].n` / `.e` | name as printed on the list / English name |
| `roster[].p` | phone, digits only, no `+852` |
| `roster[].s` / `.g` / `.t` | school / group (`Tertiary`, `White`, `Yellow`, `Purple`) / `Tertiary` or `Secondary` |
| `roster[].c` | recruiter company (`Rainmaker`, `Univibes`, `Youth`); empty = direct invite |
| `arr[pid]` | the winning arrival for that person |
| `arr[].t` | ISO-8601 UTC timestamp — display in Asia/Hong_Kong |
| `arr[].h` / `.st` | helper name / station name |
| `arr[].ot` | `"Y"` on time (before the cut-off), `"N"` late |

Groups carry the event's colour code: `Tertiary` = university/college (orange),
`Secondary` splits into `White`, `Yellow`, `Purple`. Legacy `A/B/C` values map to
White/Yellow/Purple on read, so an old list keeps working.
| `arr[].w` | `true` = walk-in (no recruiter fee) |
| `dupes[]` | same student found on two recruiters' lists — fee risk, resolve by hand |
| `stations` | `{"Station 1": {h:"Amy", d:"device-id", t:"ISO", live:true}, …}` — one entry per fixed station |
| `stationList` | `["Station 1","Station 2","Station 3","Station 4"]` — render order, server-owned |

## POST `{EXEC_URL}`

`Content-Type: text/plain;charset=utf-8` **on purpose**: that is a CORS-safelisted
value, so the browser sends no preflight and Apps Script (which does not answer
`OPTIONS`) accepts it. The body is still JSON.

```json
{"pin":"4821","act":"checkin","pid":"RM001","key":"RM001",
 "name":"陳寶瑜","school":"香港中文大學","type":"大學","group":"",
 "phone":"63921161","company":"Rainmaker",
 "helper":"Station 1 · Amy","station":"Station 1 · Amy"}
```

| `act` | Effect |
| --- | --- |
| `checkin` | appends one arrival row for a pre-registered `pid` |
| `walkin` | appends one arrival row with `walkin=Y`; `company` defaults to `Walk-in` |
| `undo` | sets the `void` column to `Y` for `key`; the row stays for audit |
| `ping` | no write; returns `{ok:true,pong:true,ts,cutoff}` |
| `station_claim` | take or refresh a station lease; body adds `station`, `helper`, `device` |
| `station_release` | free every station held by `device` |

Responses:

```json
{"ok":true,"dup":false,"key":"RM001","at":"2026-12-12T01:02:03.000Z","ontime":"Y","company":"Rainmaker"}
{"ok":true,"dup":true,"self":true, "key":"RM001","at":"...","helper":"Station 1","ontime":"Y"}
{"ok":true,"dup":true,"self":false,"key":"RM001","at":"...","helper":"Station 2 · Ben","ontime":"Y"}
{"ok":false,"error":"PIN"}
```

### Station leases

One device holds one station at a time; the grid on every other device renders
the holder, so a second helper cannot take Station 1 while it is busy.

```
POST {"pin","act":"station_claim","station":"Station 1","helper":"Amy","device":"dev-ab12"}
  -> {"ok":true,"held":true,"station":"Station 1","helper":"Amy"}
  -> {"ok":false,"taken":true,"station":"Station 1","helper":"Amy","at":"ISO"}   # someone else holds it

POST {"pin","act":"station_release","device":"dev-ab12"}
  -> {"ok":true,"released":true}
```

| Rule | Value |
| --- | --- |
| Lease TTL | 180 s (`STATION_TTL_SEC` in `gas/Code.gs`), refreshed by a heartbeat every 45 s |
| Stale lease | claimable by anyone — a crashed or closed tab cannot lock a station |
| Re-claim | the holder re-claiming their own station is a no-op refresh (safe every 45 s) |
| Storage | `Stations` tab: `station / helper / device / last_seen` |

`device` is a random id kept in `localStorage`; it is what distinguishes two
browsers that typed the same helper name. Clearing the `Stations` tab frees all
four stations immediately.

### `key` for check-in vs walk-in

| Action | `key` sent |
| --- | --- |
| roster check-in | `pid` — replaying it is always the same person |
| deliberate re-check-in ("重複簽到") | `pid + "-" + timestamp` — a NEW key, so the server treats it as a fresh attempt and the `pid` rule decides |
| walk-in | `pid`, where the client generates `W…` **once per dialog** — a double tap reuses the same key |

### Error codes

| Error | Cause | Client behaviour |
| --- | --- | --- |
| `PIN` | wrong PIN | clears the PIN, asks for it again |
| `BUSY` | script lock or rate limit | retried by the queue, no data lost |
| `BAD_ACTION` | unknown `act` | dropped, logged in the dead-letter list |
| `NOT_FOUND` | `undo` with an unknown key | ignored |

## Idempotency

`key` is the identity of the write, not the request.

* For a roster check-in the client sends `key = pid`.
* For a manual "check in again" it sends `key = pid + "-" + timestamp`.
* Replaying a key already in `Arrivals` never appends a second row — it returns
  `dup:true, self:true`. This is what makes a retry after a dropped connection safe.

Server-side order inside the script lock:

1. same `key` already present → `dup:true, self:true`, no write
2. same `pid` already present → `dup:true, self:false`, no write (first station wins)
3. otherwise append

## Client queue and merge rules

Each station keeps `localStorage` keys:

| Key | Contents |
| --- | --- |
| `gt_state_v1` | last server snapshot — the instant-render cache |
| `gt_queue_v1` | writes not yet confirmed by the server |
| `gt_dead_v1` | writes that failed more than 30 times |
| `gt_cfg_v1` | station name (the PIN lives in `sessionStorage`) |

`QueueItem`:

```js
{
  id: "x1759...",       // unique per tap
  pid: "RM001",         // who
  key: "RM001",         // idempotency key sent to the server
  act: "checkin" | "walkin",
  name, school, type, group, phone, company,
  helper, station,      // who did it and where
  ts: "…ISO…",          // tap time (shown immediately, before the server answers)
  tries: 0,             // give up at 30 -> moved to gt_dead_v1
  failedAt: "…ISO…"     // only on dead-letter items
}
```

Merge rule on every snapshot:

* the server snapshot **replaces** the local state — `arr` is authoritative
* a queued item whose `pid` (or `key`) now appears in `arr` is removed; if the
  winning helper is somebody else, the station shows
  `重複簽到：<name> 已由 <helper> 於 <time> 簽到`
* a queued item never seen by the server stays queued and is retried every 6 s
* 30 failed attempts move it to the dead-letter list, which renders a red banner
  on the list with a one-tap retry — a failed write is never silently discarded

## Time zone and cut-off

`arr[].ot` is computed **server side** in `Asia/Hong_Kong`, so a laptop with the
wrong clock cannot change who is billable. `Config!cutoff` (default `09:10`) is
the only knob — the client renders times in the same zone for display only.
