# Azzaituna content

`content.json` is the live content of the Azzaituna mosque app (announcements, lessons,
adhkar, iqamah rules, Jumu'ah sessions). The app downloads it on start and caches it.
Edit the file on GitHub and commit; devices pick it up on their next refresh.
Rows use the same fields as the former database tables (see the app repo's `supabase/schema.sql`).

## Validation rules

`.github/scripts/validate-content.mjs` fails the workflow (and so blocks every push notification)
when `content.json` breaks any of these rules. They mirror what the app accepts: a row the app
cannot read is dropped silently, and some mistakes (a `null` row, a missing date key, a
`weekly_days` that is not a list) make it reject the whole update and keep its old copy.

- **File**: valid JSON, at most 1 MB, a JSON object with the five lists `lessons`,
  `announcements`, `adhkar`, `iqamahRules`, `jumuahSessions`. `lessons`, `announcements` and
  `adhkar` cannot all be empty. No number may be `NaN` or infinite (e.g. `1e400`).
- **Every row** is an object (no `null`), with `id` matching `^[a-z0-9-]{1,64}$` (lowercase
  letters, digits and `-`) and unique within its list, `mosque_id` equal to `"azzaituna"`, and
  `updated_at` a date-time.
- **Date-times** are strictly `YYYY-MM-DDTHH:mm:ss`, optionally `.sss` (exactly 3 digits), then
  `Z` or `+hh:mm`/`-hh:mm`, with a real calendar date and a year from 2000 to 2100. No zone-less
  dates, no other formats, so the app and the workflow read the same instant.
- **announcements**: `title_ar/it/en` (at most 120 characters each) and `body_ar/it/en` (at most
  2000 characters each) are strings that are not empty once zero-width characters
  (U+200B-U+200F, U+2060, U+FEFF) and spaces are removed, and contain no bidirectional
  override/isolate controls (U+202A-U+202E, U+2066-U+2069). `priority` is `normal` or `urgent`.
  `starts_at` and `published_at` are required date-times; the key `expires_at` is required, its
  value `null` or a date-time after `starts_at`.
- **Images** (optional): `image_url` is `null`/absent, or a link starting with
  `https://raw.githubusercontent.com/AnasOsman1/azzaituna-content/` (so: an image committed to
  this repository) with no `@`, port, `?` query, `#` fragment, IP address, encoded dots/slashes
  or `.`/`..` segments. With an `image_url`, `image_width` and `image_height` are both required:
  whole numbers from 1 to 8000 whose ratio is between 1:4 and 4:1. Without one, both must be
  absent or `null`.
- **lessons**: `topic_*` non-empty in all three languages; `teacher_*` and `location_*`
  either all three non-empty or all three absent/`null`. The keys `starts_at`, `weekly_days`
  and `after_prayer` must be present (`null` where unused). An event is **weekly**
  (`weekly_days`, a list of 1-7 weekdays, 0 = Sunday) or **one-off** (`on_date`,
  `YYYY-MM-DD`, or the older `starts_at` date-time). It starts after a prayer
  (`after_prayer`) **or** at a clock time (`at`, `HH:MM`, optional `until` later than it),
  never both. Optional: `kind` (`lesson`, `school`, `special`; default `lesson`),
  `detail_*` (a one-line detail under the title, all three languages or none, at most 80
  characters; the Pi display keeps the tafsir lesson's surah there), `cancelled_dates` (list of
  `YYYY-MM-DD`), `announcement_id` (an announcement's `id`; tapping
  the card opens it). `sort` is an integer. Rows with `at` or `on_date` are shown only by app
  builds with the week planner (older builds leave them out).
- **adhkar**: `collection` is `morning`, `evening` or `general`; `arabic`, `translation_*` and
  `source` non-empty; `repetitions` a whole number of at least 1; `sort` an integer.
- **iqamahRules**: every column present (`null` where unused). `prayer` is `default` or a prayer
  name, `rule_type` `fixed` (needs `fixed_time` `HH:MM`) or `offset` (needs `minutes` 0-180;
  optional `round` 1-60, `not_before`/`not_after` `HH:MM`). `season_from`/`season_to` are set
  together as `MM-DD`, `on_date` is `YYYY-MM-DD`, never both, and never with `default`. Two rules
  for the same prayer and season/date are rejected (the app would keep only one).
- **jumuahSessions**: `khutbah` and `iqamah` are `HH:MM`; `sort` an integer.

### Isha (or any prayer): automatic or set

The iqamah of a prayer follows its rule in `iqamahRules`; edit that row to switch:

- **Automatic** (follows the adhan, which the app calculates): `"rule_type": "offset"` with
  `"minutes": 5` (adhan + 5 min), `"fixed_time": null`. Optional `round` (round to the nearest
  multiple of N minutes, as the app does), `not_before` / `not_after` (`HH:MM`) to clamp it.
- **Set** (same clock time every day): `"rule_type": "fixed"`, `"fixed_time": "19:30"`,
  `"minutes": null`. If the set time falls before the adhan on some day, the app shows adhan + 5.

To change it only for part of the year, add a second row for the same prayer with
`season_from` / `season_to` (`MM-DD`), or for one day with `on_date` (`YYYY-MM-DD`). Those rows
win over the base row (`isha-base`) in their dates. Commit, and phones pick it up within about
five minutes of opening the app. Users who turned on notifications also get a push for the
change when it takes effect within 14 days (see
[Push notifications for iqamah changes](#push-notifications-for-iqamah-changes)).

Every value the scripts print in the Actions log is JSON-escaped and shortened, so text in
`content.json` can never inject workflow commands (`::add-mask::`, `::warning::`, ...).

## Push notifications for new announcements

`.github/workflows/content.yml` has two jobs:

- **validate** (every pull request and push that touches `content.json` or the scripts): runs the
  unit tests and `node .github/scripts/validate-content.mjs` (the rules above).
- **push** (only after **validate** passes, on pushes to `main` and manual runs): runs
  `.github/scripts/send-push.mjs`. It sends every announcement that
  - is **active** now (`published_at` and `starts_at` not in the future, `expires_at` empty or in
    the future),
  - was **published within the last 48 hours** (`published_at`), and
  - is **not yet in the send ledger** (the record of what has been sent, see below).

  For each one it sends one Firebase Cloud Messaging notification to each of the topics
  `announcements-ar`, `announcements-it` and `announcements-en`: title (cut to 65 characters)
  and body (cut to 140 characters) in that language, Android channel `announcements`, data
  `{screen: "announcements", id}`.

  Because the ledger, not the git diff, decides, a fix-forward works: if a commit adds an
  announcement but fails validation (nothing is sent), the commit that fixes it sends it. A topic
  that failed is retried by the next run. Editing an announcement that was already sent sends
  nothing; to notify again, add it under a new `id`.

  **Before sending** it first waits 5 minutes. `raw.githubusercontent.com` is many servers, and
  each keeps its own copy of the file for 5 minutes (as each phone may); a query added to the
  address does not get past that copy. After 5 minutes every copy made before the commit has run
  out, so a tap on the notification finds the announcement. (On 2026-12-09, without this wait, the
  notification went out 25 s after the commit and the server the phones in Italy read from still
  had the older file for 3 more minutes.)

  Then it checks the public `content.json` the app downloads
  (`https://raw.githubusercontent.com/AnasOsman1/azzaituna-content/main/content.json`) until it
  lists every id about to be sent, every 15 s for at most 6 minutes. This check reads from one
  server only, not the one a phone reads from, so it is a safety net and not the protection. If
  the id is still not there after 6 minutes it logs a warning and sends anyway.

  **Failures**: each message is tried up to 3 times (network errors, HTTP 429 and 5xx). One
  failing message never stops the others; failures are listed at the end and the job fails, so
  **Re-run failed jobs** retries only what is missing.

The service-account secret is given only to the live send step, which runs only on `main`.
Checkouts do not keep the GitHub token (`persist-credentials: false`) and the workflow token is
read-only (`contents: read`).

### The send ledger

The ledger is a small JSON file (`fcm-ledger/sent.json`: `"<id>|<topic>": "<time sent>"`, plus
the iqamah keys described [below](#push-notifications-for-iqamah-changes)) kept in the GitHub
Actions cache. Each live run restores the newest copy, adds what it sent and saves a
new copy (entries older than 180 days are dropped). Push jobs run one at a time across all
commits, so two runs never use the ledger at once; if several pushes queue up, GitHub keeps only
the newest waiting run, which sends everything the skipped ones would have. A run that queues
behind another still makes its own 5-minute wait, so the second of two publishes made within
5 minutes is notified up to about 10 minutes after it.

**Cold start** (no ledger: the first run after this change, or the cache was evicted because no
live run happened for 7 days): the announcements present in the commit before the push are
recorded as already handled without sending, then the rules above apply, which is the same as
the original "new in this push" behaviour. If that previous commit is not available either (first
push, force push), every current announcement is recorded and nothing is sent.

### One-time Firebase setup (repository owner)


1. Open <https://console.firebase.google.com>, **Add project** (e.g. `azzaituna`); Google
   Analytics is optional.
2. In the project, **Add app > Android**, package name `it.azzaituna.app`. Download
   `google-services.json` and add it to the **app** repository (not this one), as its README
   describes.
3. **Project settings > Service accounts > Firebase Admin SDK > Generate new private key**. A
   JSON file downloads. Keep it private; never commit it.
4. In this GitHub repository: **Settings > Secrets and variables > Actions > New repository
   secret**, name `FCM_SERVICE_ACCOUNT_JSON`, value = the whole content of that JSON file. Then
   delete the downloaded file from your computer.
5. In Google Cloud Console (same project), **APIs & Services > Library**, search
   **Firebase Cloud Messaging API** (the V1 API, not the legacy one) and make sure it is
   **Enabled**.

The project id is read from the key file, so nothing else needs configuring. The app must
subscribe each device to `announcements-<language>` and create the `announcements`
notification channel.

### Testing with a dry run

- On GitHub: **Actions > Content > Run workflow**, keep **Dry run** ticked. The log of the
  **push** job prints the exact messages a live run would send now (it reads the current send
  ledger but never saves it; **before** matters only if there is no ledger, or for iqamah rules
  if the ledger has no iqamah entries yet). No secret is used,
  nothing is sent and nothing is waited for. Unticking **Dry run** on `main` sends for real.
- Locally (Node 20 or newer, no `npm install` needed):

  ```sh
  node --test .github/scripts/*.test.mjs
  node .github/scripts/validate-content.mjs
  BEFORE_SHA=HEAD~1 DRY_RUN=1 node .github/scripts/send-push.mjs
  ```

  Without `FCM_LEDGER_PATH` a local run is a cold start (see above). `NOW=2026-11-01T10:00:00Z`
  overrides the clock; `PUBLISH_SETTLE_MS=0` skips the fixed 5-minute wait and
  `PUBLISH_WAIT_MS=0` the check of the public file (a dry run makes neither).

### Sending an announcement

1. Add a new object to `announcements` in `content.json` with a **new, never-used `id`**, all six
   text fields, `priority`, `starts_at`, `published_at` (set it to now) and `expires_at` (or
   `null`), plus `mosque_id` and `updated_at` like the other rows.
2. Commit to `main` (directly or by merging a pull request). If it is active at that moment, the
   notification goes out a little over 5 minutes later (see "Before sending" above); check
   **Actions > Content**.
3. If validation fails, nothing is sent; fix the file and commit again, and the fixing commit
   sends it (as long as `published_at` is within the last 48 hours).

### Limitations

- **Nothing runs on a timer.** Sending happens only in a run triggered by a push to `main` that
  touches `content.json` or the scripts (or a manual run). An announcement scheduled for later
  (`starts_at` in the future) is sent by the first such run after it starts, and only if that run
  is within 48 hours of its `published_at`; otherwise it is never pushed. To notify at a given
  time, commit close to it or start a manual run then.
- **48-hour window.** An announcement whose `published_at` is more than 48 hours old is never
  pushed, even if it was never sent. A `published_at` in the future holds the push back.
- **The ledger is best-effort.** It lives in the GitHub Actions cache, which evicts entries
  unused for 7 days; after that the next run is a cold start (see above), which assumes that
  everything in the previous commit was already handled. So a cold start right after a commit
  that failed validation does not send the announcement that commit added. If the job dies
  between FCM accepting a message and the ledger being saved, a later run can send that message
  again. On Android the notification carries the tag `announcement-<id>`, so a duplicate
  replaces the earlier one in the tray rather than adding a second entry.
- Reusing an `id` that was sent within the last 180 days sends nothing; an older one counts as
  new (if its `published_at` is recent).
- The wait for the public file checks for the ids only, not for later edits to their text.
- Invalid `content.json` at the pushed commit fails the run and sends nothing.

## Push notifications for iqamah changes

The same **push** job (same safety rules: only after **validate** passes, only on `main` pushes
and manual runs, dry run without the secret, 3 tries per message, failures fail the job) also
announces changes to `iqamahRules`. Code: `.github/scripts/iqamah-push.mjs`.

**What counts as a change.** Each rule row has a *value*: `prayer`, `rule_type`, then
`fixed_time` (fixed) or `minutes`/`round`/`not_before`/`not_after` (offset), and
`season_from`/`season_to`/`on_date`. A row whose value differs from the last value handled for it
is a change, and so is a new row. Editing only `updated_at`, `mosque_id`, the order of rows, or a
column the rule type ignores (e.g. `minutes` on a fixed rule) is not. Deleting a row sends nothing.

**When it is announced** (dates in Europe/Rome):

- a base row (`<prayer>-base`, no season or date): always. If a season row of that prayer is
  active today, the text says from which day the new value applies (the day after the season).
- `default` row: always, naming the prayers that have no base row of their own; if every prayer
  has one, the default is not used and nothing is sent.
- `on_date` row: when the day is today or within the next 14 days.
- season row: when the season is active today or starts within the next 14 days.

A change outside that window (a typo fixed in a season months away, a past `on_date`) is recorded
as handled without a message, and is not announced later either. Commit such a change again
(with a different value) closer to the date if users should be told.

**The message**: one per changed row and language, to the same topics and channel as
announcements (`announcements-ar/-it/-en`, Android channel `announcements`), data
`{screen: "prayers"}`, Android tag `iqamah-<row id>-<value hash>`. Examples (English):

| Row | Title | Body |
| --- | --- | --- |
| `fajr-base` fixed `05:50` | Fajr iqamah changed | Fajr iqamah is now 05:50 |
| `isha-base` offset 5, round 15 | Isha iqamah changed | Isha iqamah is now adhan + 5 min, rounded to 15 min |
| season `11-01`..`02-28` (starts soon) | Fajr iqamah changed | From 1 Nov to 28 Feb, Fajr iqamah is 06:15 |
| season active today | Isha iqamah changed | Until 15 Nov, Isha iqamah is adhan + 10 min |
| `on_date` `2026-11-08` | Fajr iqamah changed | On 8 Nov, Fajr iqamah is 06:00 |

Arabic and Italian say the same (e.g. "تغيير موعد إقامة الفجر" / "أصبحت إقامة الفجر الساعة
05:50"; "Nuovo orario dell'iqāmah del Fajr" / "L'iqāmah del Fajr ora è alle 05:50"), with month
names in the language. For an offset rule the workflow cannot know the adhan time (the app
calculates it), so the text gives the rule ("adhan + 5 min"), not a clock time.

**Ledger keys.** For each row and topic the ledger holds one key,
`iqamah:<prayer>:<row id>:<value hash>|<topic>` (the hash is 16 hex characters of SHA-256 of the
value). It records the last value handled for that row. Sending (or recording without a message)
a new value replaces the row's previous key, so:

- the same change is never sent twice: a re-run, a manual run, or a later unrelated push finds
  the key and skips it; a topic that failed is retried by the next run (only that topic);
- a revert works: 05:45 -> 05:50 -> 05:45 -> 05:50 announces every step, because each step
  differs from the value recorded just before it;
- the key contains `:`, which an announcement id cannot, so it never collides with an
  announcement key;
- every live run refreshes the keys of the current rows, so an unchanged rule never ages out of
  the 180-day ledger (and so is never re-announced).

Because the ledger, not the git diff, decides, a fix-forward works as for announcements: a rule
change in a commit that failed validation is announced by the commit that fixes it.

**Cold start.** If the ledger has no iqamah key (no ledger at all, or the first run after this
feature was added), the rules at the previous commit (`BEFORE_SHA`) are recorded as handled first,
so only what this push changed is announced. Without a usable previous commit, the current rules
are recorded and nothing is sent.

**Waiting for the public file.** Before sending, the job waits as for announcements (5 minutes,
then up to 6 more until the public `content.json` shows each changed row with its new value), so
a phone that opens the app on the notification already sees the new iqamah.

**Limits.**

- Nothing runs on a timer: a season row edited weeks ahead is not announced when it starts.
- Deleting a row (for example ending a season early or removing a one-day override) sends nothing.
- Two changed rows of the same prayer in one push send two notifications.
- A base-row change says "is now" even if an `on_date` override of that prayer applies today
  (only active seasons are taken into account).
- A dry run with no ledger (locally, or on GitHub after the cache was evicted) uses `BEFORE_SHA`
  as the baseline, so it shows what changed since that commit.
- The app opens on a tap; whether it goes to the prayer screen depends on the app handling
  `data.screen == "prayers"`.
