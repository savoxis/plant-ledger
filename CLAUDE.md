# Plant Ledger — agent notes

This is Toni's personal houseplant tracker. Self-hosted, single-user,
no real accounts. If you're reading this, you're probably here to help
her add a plant, log a care event, manage photos, or answer a question
about her collection by talking to the live app — not to develop the
app itself (though this doc holds for that too).

Treat her plant data like anything else personal: don't delete or
overwrite something because it seemed implied. If a request is
destructive (removing a plant, removing a photo) and there's any
ambiguity about which one she means, ask rather than guess. Deleting a
plant is a soft delete (recoverable from Trash for 30 days), but still
confirm before doing it — "recoverable" isn't the same as "fine to do
casually."

## Talking to the app

It's a plain HTTP + JSON API. No SDK, no auth complexity beyond one
optional shared password.

- **Base URL:** ask, or check the environment you're running in —
  locally it's usually `http://localhost:3210`, in production it's
  `https://greatestnotion.com`. Don't guess a URL you haven't confirmed.
- **Auth:** if the deployment has `AUTH_PASSWORD` set, every request
  needs HTTP Basic Auth (`curl -u anyuser:<password> ...` — the
  username is ignored, only the password is checked). If you don't
  already know the password from context, ask rather than trying
  passwords — **the app locks out after 5 wrong attempts** (exponential
  backoff, up to 15 minutes), and that lockout blocks legitimate
  requests too, including yours. Never brute-force or retry-loop this
  endpoint. Never print the password back into a transcript she didn't
  already provide it in.
- All bodies are JSON except photo upload, which is `multipart/form-data`.

## Data model

A plant:

```
{
  "id": "p1a2b3c4d5e6",
  "name": "Monstera 'Burle Marx Flame'",
  "nickname": "",
  "room": "Living Room",
  "group": "group-1",
  "status": "confirmed",
  "notes": "Fenestrating well on the new leaf.",
  "propagating": false,
  "newLocation": "",
  "pricePaid": 12.5,
  "isFree": false,
  "savedValue": 0,
  "parentId": null,
  "parentName": null,
  "pottedAt": null,
  "deletedAt": null,
  "flagged": false,
  "photos": [{ "id": 7, "url": "/photos/p1a2b3c4d5e6-172...jpg" }],
  "log": [{ "date": "2026-06-02", "type": "Soil", "note": "Repacked with extra perlite" }]
}
```

### `nickname` — optional pet name, shown under the real name

Free text, defaults to `""`. Purely cosmetic: it is displayed in italics
under `name` on the card and is searchable, but never replaces `name`
(the real species/cultivar name stays authoritative). Accepted on
POST and PUT, audited and undoable like `name`.

### `parentId` — lineage, not care group

Don't confuse this with `group`. `group` is light/water needs
(below). `parentId` links a cutting to the plant it was taken from —
set it to another plant's `id` when she describes something as split
or propagated off an existing plant ("took a cutting from the big
monstera"). `parentName` is resolved server-side for display; don't
send it back, it's read-only.

### `pottedAt` — set automatically, don't send it yourself

Stamped the moment `propagating` flips from `true` to `false` via any
update. Read-only from the API's perspective — it's how "propagating
→ potted up" transitions get a date without anyone having to remember
to record one.

### `deletedAt` — read-only, means the plant is in the trash

Non-null only for trashed plants (which `/api/plants` excludes
entirely — see the Trash section below).

### `flagged` — the "gather list" toggle, not a durable fact

Boolean, defaults `false`. It's how the UI's star button works: she
taps it on a plant while walking through a watering round to mark
"needs replanting, come back to this one," then opens the Gather List
view to see everything she starred at once before making one trip to
gather supplies. Toggle it with a plain `PUT {flagged: true}` (or
`false`) if she asks you to add or remove something from that list by
name. It's deliberately excluded from the audit trail and from undo —
it's ephemeral task state, not a change worth a permanent history
entry.

### `pricePaid`, `isFree`, `savedValue` — what it cost, whether it was free, what it saved

`pricePaid` is a number or `null`. `null` means "not recorded" — she
never said. `isFree` is a separate boolean: the Free checkbox. A plant
marked free is never counted as money spent, even if `pricePaid` holds
an amount; that amount is what it would have cost, and it counts
toward the "saved on free plants" total instead.

For backward compatibility, sending `pricePaid: 0` without `isFree`
also marks the plant free. Sending `isFree` explicitly always wins.
Sending some other `pricePaid` without `isFree` leaves the flag alone.

`savedValue` is read-only and computed by the server for free plants
(0 for everything else): the plant's own `pricePaid` if it's above
zero, otherwise the price of the plant it was propagated from
(`parentId`), walking up through free parents to the first one that
was bought. Trashed parents still count. If she mentions a price while
adding or describing a plant, set `pricePaid`; if she doesn't say,
leave it `null`.

The header on the live site shows `$X spent so far · N free · $Y saved
on free plants`.

### `group` — fixed enum, do not invent new values

This drives a "suggested shelf" feature elsewhere in the app, so it
has to be one of exactly these five strings:

| value | meaning | use when she says something like... |
|---|---|---|
| `group-1` | Bright indirect light, keep consistently moist | "likes it moist", "don't let it dry out", most tropical foliage |
| `group-2` | Bright-medium light, let dry between waterings | "let it dry out a bit", "medium light is fine" |
| `group-3` | Bright light, drought-tolerant | "likes it dry", "drought tolerant", succulents/cacti-adjacent |
| `special` | Needs its own dedicated care approach, doesn't fit the shelf groups | anything unusual — carnivorous, orchid, aquatic, etc. |
| `unsure` | Not sorted into a care group yet | default — use this if she hasn't said enough to place it, or you're not confident. **Prefer `unsure` over guessing.** |

### `status` — fixed enum

- `confirmed` — she's sure of the ID (default; use unless she signals doubt)
- `tentative` — probably right, not fully sure
- `unconfirmed` — genuine unknown ("no idea what this cutting is")

### `room` — free text, but prefer the known set

`Office`, `Living Room`, `Plant Room`, `Outside`, `Other` are the
rooms the UI pre-populates as filters/dropdown options. If she names
one of these, use it verbatim (exact spelling/casing). If she names
something else entirely (e.g. "the bathroom"), just use what she said
— `room` isn't constrained server-side.

### `propagating` — boolean

Only `true` if she explicitly says it's a cutting, offset, or
otherwise being propagated/rooted (e.g. "rooting in water",
"propagating a cutting"). Don't infer this from anything else.

### Log entries — `type` is one of `Watering` / `Soil` / `Fertilizer` / `Repot` / `Other`

**Watering is tracked** (it used to not be; she asked for it). Every
card has a 💧 Watered button that adds a `Watering` log entry. Everything
else about watering is *derived* from those entries, so there is nothing
else to keep in sync. These fields are read-only on a plant:

- `lastWatered` — date (`YYYY-MM-DD`) of the latest `Watering` entry, or
  `null` if none. The timer doesn't start until the first one is logged.
- `wateringCount` — number of distinct days it's been watered.
- `wateringIntervalDays` / `wateringIntervalSource` — how often it gets
  watered, and where that number came from: `learned` (median of the last
  few gaps between her waterings; needs at least 3 waterings),
  `default` (a starting guess by care group until then: group-1 6 days,
  group-2 10, group-3 21, special 7, unsure 10), `custom` (she set it), or
  `off` (interval 0, no reminders).
- `nextWaterDate` — `lastWatered` + interval, or `null`.

The learned interval is how often *she* waters, which is only the plant's
need if she waters when it actually needs it. That's why there's an
override. Set it with `PUT {wateringIntervalDays: N}`; `0` means no
reminders (a bulb in a water vase, a cutting rooting in a glass); `null`
goes back to automatic. It's audited and undoable like other fields.

Log watering with `POST /api/plants/:id/water` (or `bulk-logs` with
`type: "Watering"` for several). **Send `date` as her local day**
(`YYYY-MM-DD`); the server runs in UTC, so omitting it can be a day ahead
of Oregon in the evening. If she says "I watered the pothos today," log
it. A mistaken tap is undone with `DELETE /api/plants/:id/water/last`,
which only ever removes a `Watering` entry.

### Photos

Multiple per plant, ordered newest first (so `photos[0]`, the card icon, is always the most recent upload). Uploading never replaces
existing photos — it adds one. Server-side, every upload gets
auto-rotated, resized to fit 800×800, and re-encoded as JPEG — don't
pre-process images before sending.

### Room photos — one per room, not part of a plant record

A separate concept from plant photos: one representative group shot
per room (e.g. a photo of the whole Plant Room shelf), shown next to
the room heading in the UI, not tied to any individual plant. Keyed by
the room name string itself, since rooms aren't a normalized entity
anywhere else in this app — see the room photo endpoints below.
Uploading **replaces** whatever photo was there before (opposite of
plant photos, which always add to the list) — a room only ever has the
one current shot. If she renames all the plants in a room to a
different room string, the new room name starts with no photo of its
own; the old room's photo doesn't automatically follow.

## API reference

| Method | Path | Body | Notes |
|---|---|---|---|
| GET | `/api/health` | — | no auth required |
| GET | `/api/plants` | — | full list, use this to answer questions about her collection. Excludes trashed plants. |
| POST | `/api/plants` | `{name, nickname, room, group, status, notes, propagating, pricePaid, isFree, parentId, wateringIntervalDays}` | `name` and `room` required, everything else optional (defaults: `group: "unsure"`, `status: "confirmed"`, `pricePaid: null`) |
| PUT | `/api/plants/:id` | any subset of the same fields, plus `flagged` (gather-list toggle, PUT-only — can't be set on create) | partial update, only send what's changing. Response may include a `warning` string (see Data integrity below) — surface it to her, don't just discard it. |
| DELETE | `/api/plants/:id` | — | soft delete (moves to trash, recoverable for 30 days) — still confirm with her first |
| POST | `/api/plants/:id/restore` | — | takes a plant out of the trash |
| DELETE | `/api/plants/:id/permanent` | — | permanently deletes a plant that's already in the trash — **actually destructive, unrecoverable, confirm explicitly.** Fails on a plant that isn't trashed yet (soft-delete it first). |
| GET | `/api/plants/trash` | — | list of trashed plants |
| GET | `/api/plants/:id/audit` | — | field-level change history for one plant: `{field, oldValue, newValue, source, at}` per entry, newest first |
| POST | `/api/plants/:id/undo` | `{count}` (optional, default 1) | reverts the most recent `count` field changes (not deletes — use restore; not photos — add/remove them directly) |
| POST | `/api/plants/:id/logs` | `{type, note, date}` | `date` (`YYYY-MM-DD`) is optional and defaults to today in UTC; send her local day |
| POST | `/api/plants/:id/water` | `{date, note}` (both optional) | logs a `Watering` entry; returns the plant with updated `lastWatered` / `nextWaterDate` |
| DELETE | `/api/plants/:id/water/last` | — | removes only the most recent `Watering` entry (undo for a mistaken tap); 404 if none |
| GET | `/api/watering/due` | `?date=YYYY-MM-DD` (optional) | `{date, due: [...], notStarted: [...]}`; `due` is plants due on or before that day, most overdue first; `notStarted` is plants with no watering logged yet (their timer hasn't begun). Plants with reminders off are in neither. |
| POST | `/api/plants/:id/photos` | multipart, field name `photo` | adds one photo; call once per file for multiple |
| DELETE | `/api/plants/:id/photos/:photoId` | — | removes one specific photo by its numeric id (from the `photos` array) |
| GET | `/api/rooms/photos` | — | `{roomName: url}` map of every room that currently has a photo set. Rooms with none are simply absent from the object — no `null` entries. |
| POST | `/api/rooms/:room/photo` | multipart, field name `photo` | sets/**replaces** that room's one photo (URL-encode the room name, e.g. `Living%20Room`) |
| DELETE | `/api/rooms/:room/photo` | — | removes that room's photo. 404s if the room doesn't currently have one. |
| GET | `/api/export` | — | full JSON snapshot, useful if she asks "what do I have" in bulk |
| GET | `/api/claude-snapshot` | — | everything `/api/plants` has, plus every photo embedded as a base64 data URI in one response. Use this specifically when you need to actually *see* her plants (identifying something from a photo, checking on a plant's visible condition) — it's heavier, so don't use it for plain text questions `/api/plants` already answers. |
| POST | `/api/plants/bulk-update` | `{ids: [...], changes: {...same fields as PUT...}}` | applies the same partial update to every id; returns `{updated, notFound}`. Resolve names to ids via `/api/plants` first — never fuzzy-match names server-side or here. |
| POST | `/api/plants/bulk-logs` | `{ids: [...], type, note, date}` | adds the same log entry to every id (`date` optional, as above); returns `{updated, notFound}`. With `type: "Watering"` it's "I watered all of these". |
| POST | `/api/plants/confirm-moves` | `{ids: [...]}` (optional) | applies every listed plant's pending `newLocation` as its actual `room` and logs the move — same as the UI's "Confirm move" button, just for many at once. Omit `ids` to apply to every plant that currently has a pending move. |

There's deliberately no bulk delete. Removing a plant is one call per
plant, always — a single bad bulk-delete request is exactly the kind
of mistake that shouldn't be possible to make in one shot.

### Data integrity: audit trail, source tagging, drift warnings

Every field-level change (create, update, delete, restore, photo
add/remove) is recorded in an audit log, tagged with where it came
from. You don't need to do anything to make this happen — every
request you make through this API is automatically recorded as
`source: "agent"` (the web UI tags its own requests `"ui"`); there's
no header for you to set. This is purely a transparency mechanism so
a human reviewing history can tell what an AI touched.

If a `PUT`/`bulk-update` response includes a `warning` field, it means
the notes you just saved mention a room name that doesn't match the
plant's actual `room` field, and you didn't change `room` in the same
request — a real gap that let entries drift out of sync with reality
in the past. Don't ignore it: either you meant to update `room` too
(go do that), or tell her the note and the room field disagree.

### Example: add a plant from a casual description

She says: *"Add the new pothos cutting in the office, it's rooting in
a jar, bright light."*

```bash
curl -s -u anyuser:$AUTH_PASSWORD https://greatestnotion.com/api/plants \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Pothos cutting (jar)",
    "room": "Office",
    "group": "group-1",
    "status": "unconfirmed",
    "propagating": true,
    "notes": "Rooting in a jar of water."
  }'
```

(`status: unconfirmed` here because it's an unidentified cutting, not
because propagating implies uncertainty — those are independent fields.)

### Example: log a repot

```bash
curl -s -u anyuser:$AUTH_PASSWORD https://greatestnotion.com/api/plants/p1a2b3c4d5e6/logs \
  -H 'Content-Type: application/json' \
  -d '{"type": "Repot", "note": "Sized up to a 6in pot, fresh chunky mix."}'
```

## Repo map (if you're changing the app itself, not just using it)

- `server.js` — the entire backend: schema, migrations, all API routes. Single file, no framework beyond Express.
- `public/index.html` — the entire frontend: one static page, vanilla JS, no build step. Styling is the "Glass Sky" blue theme (see design tokens as CSS custom properties at the top of the `<style>` block).
- `seed-data.json` — only used to seed a genuinely empty database on first boot. Never touched after that.
- `README.md` — deployment, Docker, Unraid, backup, and NPM reverse-proxy details.
- Schema changes: SQLite via `better-sqlite3`, migrations are additive and idempotent in `server.js` (see the `photos` table migration for the pattern) — never a destructive column drop against live data without asking first.

## The account-level skill

There's an account-level Claude Skill named `plant-ledger` (not part
of this repo — it lives in the account's skill settings, not
`.claude/skills/`) that operates the live app on Toni's behalf: it
knows the base URL, the password, and the same rules in this file. If
you're improving app behavior described here — new fields, new
endpoints, changed semantics — the skill likely needs a matching
update too so it doesn't fall out of sync. Ask whether to update it;
there's no tool that saves a skill change automatically, it has to be
repackaged and the person has to click "Save skill" themselves.
