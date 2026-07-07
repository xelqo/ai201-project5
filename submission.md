# Mixtape — Project 5 Submission

## AI Usage

I worked this project with Claude Code (Opus 4.8) as a navigation-and-explanation assistant, under a
strict rule: **AI never diagnosed a bug before I had read the relevant code and reproduced the behavior
myself.** The workflow was always *find it → have AI explain what I found → verify by reading/running*.
Below is specifically how AI tools were used during codebase navigation and debugging (not just writing
code):

**During codebase navigation**
- Used AI to *read the files alongside me and summarize each layer's responsibility* so I could build the
  codebase map quickly — routes vs. services vs. models, and which route delegates to which service. I
  cross-checked every claim against the source. One was wrong: AI first described the rating as a column
  stored directly on `Song`; reading `models.py` showed a **dedicated `Rating` model** with a
  `UniqueConstraint(user_id, song_id)`. I corrected the map from the source, not the summary.
- Used AI to *trace call chains top-down* — e.g. "where does `POST /songs/<id>/rate` actually end up?" —
  which pointed me from `routes/songs.py` into the right service function. I then followed each hop in the
  code myself rather than trusting the trace.

**During debugging**
- **Reproduction over assumption.** For every bug I had AI help me write small Python scripts that call the
  service functions directly against the seeded DB (faster than firing HTTP), then I *ran them and read the
  actual output*. The reproductions — not AI's reasoning — are what confirmed each bug.
- **Issue #1 (streak):** once I had narrowed the reset to a weekday comparison, I asked AI to confirm that
  Python's `datetime.weekday()` returns `6` for Sunday (Mon=0 … Sun=6). I then re-read `streak_service.py`
  myself to confirm `weekday() != 6` was the exact gate, and proved it by running the update across all
  seven weekdays.
- **Issue #4 (rating notification):** I asked AI to *structurally compare* `rate_song` and the working
  `add_to_playlist` and tell me the difference; it identified the missing `create_notification()` call. I
  verified by reading both functions and by running a before/after notification count.
- **Issue #5 (playlist):** minimal AI involvement — after my reproduction showed the query returned all 7
  rows, the `songs[:-1]` slice was self-evidently the truncation point.

**Where AI was incomplete or pointed the wrong way**
- On **Issue #3**, AI's initial explanation assumed the `outerjoin(song_tags)` in `search_service` would
  duplicate multi-tag songs — a plausible-sounding diagnosis. Running the code disproved it: the legacy
  `db.session.query(Song).all()` API auto-uniquifies ORM entities by primary key, so no duplicates ever
  surface. This is the clearest example of why I reproduced before fixing — trusting the AI here would have
  produced a "fix" for a bug that doesn't exist. I dropped #3 and reproduced #4 instead.
- More generally, AI was reliable for *explaining code I had already located* and for *language/library
  facts* (`weekday()` semantics, SQLAlchemy uniquing) but unreliable as a first-pass bug locator. Every
  diagnosis in this submission was confirmed by running code and reading the source, not by accepting an
  explanation.

## Codebase Map

Mixtape is a Flask + SQLAlchemy JSON API for a social music app. It has no frontend
and no HTML templates — every route returns JSON. The code is organized into four
layers that a request passes through in order:

```
HTTP request → routes/ (web layer) → services/ (business logic) → models.py (data) → SQLite
```

---

### Top-level files

| File | Responsibility |
|------|----------------|
| `app.py` | The application factory. `create_app()` configures the Flask app, points SQLAlchemy at `sqlite:///mixtape.db` (overridable via `DATABASE_URL`), registers the four blueprints under their URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. `db = SQLAlchemy()` is defined here at module level, which is why every other file imports `db` from `app`. |
| `models.py` | All persistence. Defines the ORM models and association tables (details below). |
| `seed_data.py` | A standalone script (`python seed_data.py`) that populates `mixtape.db` with test users, songs, playlists, friendships, and listening events so the API has data to serve. Not imported by the app at runtime. |
| `requirements.txt` | Dependencies: Flask, Flask-SQLAlchemy, SQLAlchemy, pytest, python-dotenv. |
| `instance/mixtape.db` | The SQLite database file (created at runtime; gitignored). |

---

### Data model (`models.py`)

Five entity models plus three association tables:

**Entity models**
- **`User`** — `username`, `email`, plus two denormalized streak fields carried directly
  on the row: `listening_streak` (int) and `last_listened_at` (datetime). Has a
  self-referential many-to-many `friends` relationship (via the `friendships` table).
- **`Song`** — `title`, `artist`, `album`, `genre`, `shared_by` (FK → the user who shared
  it), `shared_at`, `share_note`. The `shared_by` field is what makes "notify the original
  sharer" possible.
- **`Rating`** — a **separate** model (not a column on `Song`): `user_id`, `song_id`,
  `score` (1–5), with a `UniqueConstraint(user_id, song_id)` so a user can have at most one
  rating per song. This is why `rate_song()` does an upsert (update if exists, else insert).
- **`ListeningEvent`** — one row per listen: `user_id`, `song_id`, `listened_at`. This is the
  raw event log that both the streak logic and the feeds are computed from.
- **`Notification`** — `user_id` (the recipient), `notification_type` (e.g.
  `"song_added_to_playlist"`), `body` (human-readable text), `read` (bool), `created_at`.
- **`Tag`** — `name`; attached to songs many-to-many.

**Association tables**
- **`friendships`** — user↔user (symmetric friend graph).
- **`song_tags`** — song↔tag.
- **`playlist_entries`** — the join table between `Playlist` and `Song`. Notably, it is **not
  a plain join table**: it carries extra columns — `position` (explicit ordering, so
  playlist order is deliberate, not insertion order), `added_by`, and `added_at`. This is the
  key detail that lets playlists be ordered and lets us know who added each song.

Every model has a `to_dict()` method — this is the single serialization boundary. Services
return `to_dict()` output, and routes hand those dicts straight to `jsonify()`. There is no
separate schema/serializer layer.

---

### `routes/` — the web layer

Each file is a Flask **Blueprint**, registered in `app.py` with a URL prefix. Routes are
intentionally thin: they parse the request (`request.get_json()` / `request.args`), do
shallow presence validation, call exactly one service function, and translate the result (or
a caught `ValueError`) into a JSON response with a status code. They contain **no business
logic** and, with one small exception, do not touch the database directly.

| File | Prefix | Endpoints → service call |
|------|--------|--------------------------|
| `routes/songs.py` | `/songs` | `GET /search` → `search_songs()`; `GET /<id>` → `get_song()`; `POST /<id>/rate` → `rate_song()`; `POST /<id>/listen` → `record_listening_event()` |
| `routes/playlists.py` | `/playlists` | `POST /` → `create_playlist()`; `GET /<id>` → `get_playlist()`; `GET /<id>/songs` → `get_playlist_songs()`; `POST /<id>/songs` → `add_to_playlist()` |
| `routes/users.py` | `/users` | `GET /<id>` (reads `User` directly — the one exception); `GET /<id>/streak` → `get_streak()`; `GET /<id>/notifications` → `get_notifications()`; `POST /notifications/<id>/read` → `mark_as_read()` |
| `routes/feed.py` | `/feed` | `GET /<id>/listening-now` → `get_friends_listening_now()`; `GET /<id>/activity` → `get_activity_feed()` |

---

### `services/` — the business-logic layer

Plain Python functions with no knowledge of HTTP (no `request`, no `jsonify`). They take
primitive arguments, query the DB via `db.session`, apply rules, `commit()`, and return
either model instances or `to_dict()` lists. They signal errors by raising `ValueError`,
which the routes catch and convert to 400/404 responses. This is also where all the project's
known bugs live.

| File | Responsibility |
|------|----------------|
| `streak_service.py` | `record_listening_event()` logs a `ListeningEvent` and calls `update_listening_streak()`, which compares today's date to `user.last_listened_at` to increment, hold, or reset the streak. `get_streak()` reads the stored value. |
| `feed_service.py` | `get_friends_listening_now()` returns each friend's most recent listen within a 24h `RECENT_THRESHOLD`, deduplicated to one entry per friend. `get_activity_feed()` returns the most recent N events across all friends (no recency filter). |
| `search_service.py` | `search_songs()` matches songs by title or artist (`ILIKE`, case-insensitive) and returns them with tags. `get_song()` fetches one song by ID. |
| `notification_service.py` | `create_notification()` (low-level insert), `add_to_playlist()` (adds a song to a playlist and notifies the sharer), `rate_song()` (upserts a rating), `get_notifications()`, `mark_as_read()`. |
| `playlist_service.py` | `create_playlist()`, `get_playlist_songs()` (ordered by `playlist_entries.position`), `get_playlist()` (metadata only), `get_user_playlists()`. |

---

### `tests/`

pytest suites that call service functions directly (not through HTTP), which is only possible
*because* the logic lives in the HTTP-free service layer. Present: `test_streaks.py`,
`test_search.py`, `test_playlists.py`. Note that `feed_service` and `notification_service`
have **no test coverage**.

---

## Data flow — adding a song to a playlist triggers a notification

This is the clearest notification-producing flow in the app. It shows a request crossing all
four layers, and it touches two services (a route's service reaching into another service).

1. **Request.** Client sends `POST /playlists/<playlist_id>/songs` with body
   `{"song_id": "...", "added_by": "..."}`.

2. **Route** — `add_song()` in `routes/playlists.py`. Parses the JSON, checks that `song_id`
   and `added_by` are present (else `400`), then calls
   `add_to_playlist(playlist_id, song_id, added_by)`. It does nothing else.

3. **Service** — `add_to_playlist()` in `notification_service.py`:
   - Loads the `Song`, the adding `User`, and the `Playlist`; raises `ValueError` (→ caught as
     `400`) if any is missing.
   - Appends the song to `playlist.songs` (writes a `playlist_entries` row) and commits.
   - **The notification trigger:** it compares `song.shared_by` to `added_by_user_id`. If they
     differ — i.e. someone added *your* shared song — it calls `create_notification()` with
     `notification_type="song_added_to_playlist"` and a message naming the adder, the song, and
     the playlist. If you add your own song, no notification is created.

4. **`create_notification()`** inserts a `Notification` row addressed to `song.shared_by` (the
   recipient) and commits.

5. **Model → DB.** The `Notification(...)` instance becomes a row in `mixtape.db`.

6. **Response.** Back in the route, success returns `{"message": "Song added to playlist"}`
   with `201`.

7. **Later**, the recipient reads it via `GET /users/<id>/notifications` → `get_notifications()`,
   which returns their notifications newest-first.

The takeaway: the *notification* is a side effect that lives entirely in the service layer.
The route that added the song never mentions notifications — it just delegates, and the
service decides who, if anyone, gets told.

---

## Patterns I noticed

- **Strict route → service → model layering.** Routes are pure HTTP adapters; services are
  pure logic with no HTTP awareness; models own persistence and serialization. The one place a
  route reaches the DB directly is `GET /users/<id>` reading a `User` — everywhere else routes
  go through a service. This is deliberate: it's what lets the tests exercise logic without a
  running web server.

- **`ValueError` as the cross-layer error channel.** Services never return error codes or
  `None`-for-missing; they raise `ValueError`, and every route wraps its service call in
  `try/except ValueError` to produce a 400 or 404. Error handling is uniform because of this
  convention.

- **`to_dict()` is the only serialization layer.** Every model defines it; services return its
  output; routes `jsonify()` it. There's no Marshmallow/Pydantic schema — the model *is* the
  contract.

- **String UUID primary keys everywhere** (`generate_uuid()` default), not autoincrement
  integers — so IDs are safe to expose in URLs and generate client-side.

- **Denormalized streak fields.** `listening_streak` / `last_listened_at` live on `User` and
  are updated on write (when a listen is recorded), rather than being recomputed from
  `ListeningEvent` rows on read. Fast reads, but the stored value can drift from the event log
  if the update logic is wrong.

- **The join table carries data.** `playlist_entries` having `position`/`added_by`/`added_at`
  means playlist ordering and authorship are first-class — several features depend on reading
  that `position` column back in order.

- **Business logic is concentrated in `services/`.** Per the project brief, all known bugs live
  there; the routes and models are thin enough that a misbehaving endpoint always traces back to
  its one service function.

---

## Bug Reproduction & Root Cause Analysis

**Discipline followed: every bug below was reproduced against seeded data (`python seed_data.py`)
before any fix was written.** Reproductions were run by calling the service functions directly (the
same layer the routes call), which is how the test suite exercises them. Chosen bugs: **#1, #4, #5.**

### Issue #1 — Listening streak keeps resetting (`streak_service.py`) — FIXED

- **How I reproduced it:** the reset is calendar-dependent, so I drove `update_listening_streak(user, now)`
  directly with two controlled `now` values, holding everything else equal (a user with
  `listening_streak = 5` who listened exactly one day earlier):
  - **Control —** `last_listened = Mon 2026-07-06`, `now = Tue 2026-07-07` (`days_since = 1`):
    streak went `5 → 6` ✅ (correct increment).
  - **Trigger —** `last_listened = Sat 2026-07-04`, `now = Sun 2026-07-05` (`days_since = 1`):
    streak went `5 → 1` ❌ (reset). Identical "listened yesterday" input; the only difference is
    that `now` is a **Sunday**.
- **How I found the root cause:** started at the symptom's entry point — `POST /songs/<id>/listen` in
  [`routes/songs.py:43`](routes/songs.py#L43) → `record_listening_event()` in
  [`streak_service.py:14`](services/streak_service.py#L14) → which delegates the streak math to
  `update_listening_streak()`. Reading that function top-down, the branch structure
  (`days_since_last == 0` hold / `== 1` increment / else reset) matched the docstring exactly — except
  the `== 1` branch carried an extra `and today.weekday() != 6` clause with no counterpart in the
  documented rules. That mismatch between the spec and the code, combined with my reproduction showing
  the reset happened *only* on Sunday, made me confident this clause was the exact cause. **AI use:** I
  confirmed with Claude that Python's `datetime.weekday()` returns 6 for Sunday (Mon=0 … Sun=6), which
  verified `weekday() != 6` is precisely "not Sunday"; I then re-read the line myself to confirm.
- **The root cause:** [`streak_service.py:73`](services/streak_service.py#L73). Python's
  `datetime.weekday()` returns `6` for Sunday. The increment branch was written as
  `elif days_since_last == 1 and today.weekday() != 6:`, so when a user listened yesterday **and today
  is Sunday**, the `and` short-circuits to `False`, the branch is skipped, and control falls into the
  `else: user.listening_streak = 1` reset. There is no rule in the streak spec that treats Sundays
  specially — the weekday clause was spurious, and it silently reset every streak once a week for any
  user who listened into a Sunday.
- **Fix and side-effect check:** removed the weekday clause so the branch reads
  `elif days_since_last == 1:` — a one-line change that makes "listened yesterday" always increment,
  matching the docstring. **Boundary/side-effect verification:** re-ran the reproduction across all
  seven weekdays with `days_since = 1` → all now increment `5 → 6` (including Sunday); re-checked the
  other side of each boundary: `days_since = 0` holds at 5, `days_since = 2` resets to 1, and first-ever
  listen (`last_listened_at is None`) starts at 1. `pytest tests/test_streaks.py` → **5 passed**.

### Issue #4 — Notified when a friend adds my song, but not when they rate it (`notification_service.py`) — FIXED

- **How I reproduced it:** using seeded data, picked song *"Golden Hour"* (shared by **darius**) and
  had **nova** (a different user) rate it:
  1. `get_notifications(darius)` → **0** notifications (baseline).
  2. `rate_song(nova, golden_hour, 5)` → returned a valid `Rating(score=5)` (the rating itself saves).
  3. `get_notifications(darius)` → still **0**. New notifications from rating = **0** (expected 1).
  4. **Contrast:** `add_to_playlist(...)` for a song darius shared → darius gains **1** notification.
     This proved the notification machinery works; rating simply never invokes it.
- **How I found the root cause:** traced `POST /songs/<id>/rate` in
  [`routes/songs.py:29`](routes/songs.py#L29) → `rate_song()` in `notification_service.py`. Read the
  whole function: it validates the score, loads the song and rater, upserts the `Rating`, commits, and
  returns — with **no** `create_notification()` call anywhere in the body. Because both the working
  path (`add_to_playlist`) and the broken path (`rate_song`) live in the *same file*, I put them
  side by side; `add_to_playlist` ends with an `if song.shared_by != added_by_user_id:` block that
  calls `create_notification(...)`, and `rate_song` has no equivalent. That structural diff was the
  confirmation — this isn't a wrong comparison, it's a missing step. **AI use:** I asked Claude to
  compare the two blocks structurally to confirm the only difference was the absent notification call;
  I verified by reading both functions myself.
- **The root cause:** [`notification_service.py:73`](services/notification_service.py#L73). `rate_song()`
  persisted the rating but never created a `Notification` for the song's sharer. The feature was simply
  never implemented on the rating path, even though the exact pattern existed in the sibling
  `add_to_playlist()`. Nothing was mis-computed; a required side effect was missing.
- **Fix and side-effect check:** after the rating commit, added the same guarded notification block used
  by `add_to_playlist` — `if song.shared_by != user_id:` then `create_notification(..., "song_rated",
  "<rater> rated your song '<title>' <n> stars.")`. The `!= user_id` guard mirrors the playlist path so
  a user rating their **own** song does not self-notify. **Side-effect verification:** (1) friend rates →
  exactly **1** notification, type `song_rated`, addressed to the sharer, correct body; (2) sharer rates
  their own song → **0** notifications; (3) the rating upsert still works — re-rating updates the single
  existing row (score `5 → 2`, still one row) rather than inserting; (4) invalid scores (`9`) still raise
  `ValueError`. Full suite `pytest tests/` → **13 passed**.

### Issue #5 — The last song in a playlist never shows up (`playlist_service.py`) — FIXED

- **How I reproduced it:** read playlist *"Late Night Vibes"* (seeded with 7 entries, positions 1–7)
  two ways and compared:
  - Ground truth from the `playlist_entries` join table: **7** rows, positions `[1,2,3,4,5,6,7]`.
  - `get_playlist_songs(playlist_id)`: returned **6** songs.
  - Diff: position **7** (*"Free Throws"*) absent. Every seeded playlist consistently returned `n-1`
    songs, always missing the highest-position (last) entry.
- **How I found the root cause:** traced `GET /playlists/<id>/songs` in
  [`routes/playlists.py:34`](routes/playlists.py#L34) → `get_playlist_songs()`. The function correctly
  queries `playlist_entries` joined to `Song`, ordered by `asc(position)` — the SQL was right and my
  reproduction had already confirmed the join table held all 7 rows. So the loss had to be *after* the
  query. Reading the final line, the list comprehension iterated `songs[:-1]` instead of `songs`. The
  `[:-1]` slice is the exact and only place a row is dropped. (No AI needed here — the slice was
  self-evident once I confirmed the query returned the full set.)
- **The root cause:** [`playlist_service.py:66`](services/playlist_service.py#L66). The return statement
  was `return [song.to_dict() for song in songs[:-1]]`. Python's `[:-1]` slice returns everything
  *except the last element*, so the correctly-ordered result list was truncated by one before
  serialization — always discarding the highest-`position` song. For a single-song playlist it returned
  an empty list.
- **Fix and side-effect check:** changed `songs[:-1]` to `songs` so the full ordered list is returned.
  **Boundary/side-effect verification:** re-ran against all three seeded playlists → each now returns the
  full 7 songs **with order preserved** (compared title-by-title against `position` order); empty playlist
  → 0 songs; single-song playlist → 1 song (the case the old slice would have zeroed out).
  `pytest tests/test_playlists.py` → **3 passed**. *Side observation:* while checking related code that
  writes to the same `playlist_entries` table, I found that `notification_service.add_to_playlist()`
  appends via `playlist.songs.append()` without supplying the NOT-NULL `position` column, so adding a
  brand-new song raises an `IntegrityError`. That is a separate pre-existing defect (not one of the five
  listed issues, and unrelated to this slice); I left it untouched to keep this fix targeted.

### Issue #3 — Attempted, could NOT reproduce (documented, not chosen)

- **How I attempted it:** searched via `search_songs()` across many queries (`"night"`, single letters,
  `"Crown"`, etc.). The seed data deliberately includes songs with 3 tags (e.g. *"After Hours"*,
  *"Crown Heights Anthem"*) that should expose join-based duplication.
- **Result:** **no duplicates in any query.** For `q="night"` the raw `outerjoin(song_tags)` produces
  **5** rows (because *"After Hours"* has 3 tags), but `db.session.query(Song).all()` returns **3**
  distinct songs.
- **Why it doesn't surface:** [`search_service.py:25-35`](services/search_service.py#L25-L35) uses the
  legacy `db.session.query(Song)` API, which **auto-uniquifies ORM entities by primary key**. The
  `outerjoin` *looks* like it would duplicate a multi-tag song, but SQLAlchemy collapses the rows back
  to one per song before returning. The reported symptom cannot be triggered against this code as
  written, so per debugging discipline I set it aside and reproduced Issue #4 instead.
