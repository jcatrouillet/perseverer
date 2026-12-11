# Architecture

The goal of Perseverer is to replace Garmin Connect, Strava and intervals.icu with a single,
self-hosted app: the device and health data of the first, the activity history and records of the
second, and the training analytics and workout planning of the third, in one archive you own.

Perseverer is a self-hosted platform that collects everything a sports watch and its companion
services know about you, keeps the original bytes forever, and turns them into a fast web app, a
REST API and an MCP server an AI agent can work with.

This document describes how the system is built and why. For setup and operations see
[DEPLOY.md](DEPLOY.md); for every stored field see [DATA_DICTIONARY.md](DATA_DICTIONARY.md); for
the HTTP interface see [API.md](API.md); for the look of the web app see [DESIGN.md](DESIGN.md).

- [System overview](#system-overview)
- [Core principles](#core-principles)
- [Storage](#storage)
- [Ingestion](#ingestion)
- [Derived data](#derived-data)
- [Analytics](#analytics)
- [Writing back to Garmin](#writing-back-to-garmin)
- [REST API](#rest-api)
- [MCP server](#mcp-server)
- [Authentication and security](#authentication-and-security)
- [Frontend](#frontend)
- [Worker and schedules](#worker-and-schedules)
- [Notifications and sharing](#notifications-and-sharing)
- [Multiple athletes](#multiple-athletes)
- [Performance](#performance)
- [Configuration](#configuration)
- [Deployment topology](#deployment-topology)
- [Testing and CI](#testing-and-ci)
- [Repository layout](#repository-layout)
- [Design decisions](#design-decisions)

---

## System overview

Three containers share one data directory:

```mermaid
flowchart LR
    subgraph Sources
        GC[Garmin Connect]
        GE[Garmin export .zip]
        SE[Strava export .zip]
        AH[Apple Health export]
        EU[Eufy scale API]
        KA[Kaya logbook API]
        FF[FIT folder]
    end

    subgraph Perseverer
        W[worker<br/>APScheduler jobs]
        A[api<br/>FastAPI + MCP]
        F[frontend<br/>nginx + React SPA]
        subgraph data["/data volume"]
            R[(raw archive<br/>gzip, content-addressed)]
            S[(SQLite WAL<br/>metadata, rollups)]
            P[(Parquet<br/>per-second streams)]
        end
    end

    GC --> W
    EU --> W
    KA --> W
    GE --> A
    SE --> A
    AH --> A
    FF --> A
    W --> R & S & P
    A --> R & S & P
    W -- "workouts, courses" --> GC
    F -- "/api, /mcp, /share" --> A
    Browser --> F
    Agent[AI agent] -- "MCP / REST" --> A
```

| Container | Role |
|---|---|
| `api` | FastAPI app: REST API under `/api/v1`, MCP server at `/mcp`, OAuth endpoints, public share pages and calendar feed, Settings-page background jobs (sync now, rebuild, bulk import). Runs two uvicorn workers. |
| `worker` | APScheduler process: daily Garmin/Eufy/Kaya sync and staleness check, daily backup, daily workout push to Garmin, weekly and monthly email reports. |
| `frontend` | nginx serving the built React SPA, and reverse-proxying `/api/`, `/mcp`, `/share/` and the OAuth paths to `api`, so the whole app lives on one origin. |

All three images are built in CI and pulled by the production server; nothing is ever built on
the server itself.

## Core principles

These hold everywhere in the codebase and are the first thing to check when changing it.

1. **Raw first.** Every byte fetched from any vendor (FIT/TCX/GPX files, and the raw JSON of every
   HTTP response with its request URL, timestamp, status and SHA-256) is archived verbatim
   *before* it is parsed. Parsing is a pure function of that archive, so the entire database can
   be re-derived (`sync rebuild`) without contacting any vendor again.
2. **Never drop an unknown field.** Any FIT field, FIT message type or JSON key a parser doesn't
   map is registered in `metric_definition` rather than discarded.
3. **Idempotent ingestion.** Content hashing plus upserts: running any sync or import twice is a
   no-op.
4. **Provenance per field.** Every stored value records its source; when two sources describe the
   same thing, both are kept and a documented priority decides what is shown.
5. **Never destructive.** No sync or migration deletes raw data. Deletion is soft
   (`deleted_at`), and athlete corrections are stored as durable overrides, not edits.
6. **SI units in storage** (m, s, m/s, kg, °C, W, bpm), converted only at the presentation layer.
   Timestamps are stored as UTC plus the local UTC offset; every `DateTime` column is a naive
   datetime that is implicitly UTC (SQLite does not round-trip `tzinfo`).
7. **Additive schema evolution.** A new metric or activity type needs no migration and no code,
   only a `metric_definition` row, which parsers create on their own.
8. **Read from rollups, never scan per request.** Dashboards and calendars read precomputed
   `*_rollup` tables refreshed at ingest time.

## Storage

Everything lives under one data directory (`/data` in the containers), so a backup is one
directory and the archive is browsable with ordinary tools.

| Layer | Location | Holds | Why |
|---|---|---|---|
| Raw archive | `raw/<sha[:2]>/<sha>.gz` + `<sha>.json` sidecar, table `raw_object` | Every vendor response and file, gzipped, immutable, per-athlete content addressing | The source of truth. The JSON sidecar (not the SQLite row) is the durable catalog, so a rebuild works even after deleting the database. |
| SQLite (WAL) | `perseverer.db` | Activities, laps, splits, health observations, sleep, rollups, notes, goals, plans, config | Single file, transactional, no server; WAL lets the api and worker read while one writes. |
| Parquet | `parquet/<athlete>/<activity>.parquet` and monthly health-stream files | Full-resolution per-second activity streams and intraday health series (body battery) | Columnar, compressed, cheap to scan; never rows in SQLite. |
| DuckDB | in-process, read-only over SQLite + Parquet | Stream downsampling and multi-file scans | One SQL statement replaces Python loops for the few queries that need it. |
| Posters | `posters/<poster id>.png`, table `poster` | The year posters, rendered on request | Derived and regenerable (Pillow, [posters.py](../src/perseverer/posters.py)); the row is the background job's state. |
| Token stores | `garmin_tokens/<athlete>/`, `kaya_tokens/<athlete>/` | Vendor session tokens | Credentials are never stored; see [Writing back to Garmin](#writing-back-to-garmin). |

The schema is SQLAlchemy Core (no ORM), defined in one file, `db/schema.py`, and migrated with
Alembic. Every data table carries `athlete_id`, except the shared catalogs (`athlete`,
`metric_definition`, `oauth_client`); a schema test enforces this.

Main table groups (see [DATA_DICTIONARY.md](DATA_DICTIONARY.md) for every column):

- **Archive and runs:** `raw_object`, `ingest_run`, `metric_definition`, `merge_decision`.
- **Activities:** `activity`, `activity_source_link`, `activity_metric` (EAV for every
  per-activity scalar), `lap`, `split`, `route_geom`, `activity_stream` (Parquet pointer),
  `activity_workout`/`activity_workout_step` (the structured workout a device executed), `device`.
- **Health:** `health_observation` (EAV), `health_stream` (Parquet pointer), `sleep_session`,
  `sleep_stage`.
- **Rollups:** `day_rollup`, `period_rollup`, `health_metric_daily_rollup`,
  `health_metric_period_rollup`, `fitness_daily_rollup`, `performance_daily_rollup`, `insight`.
- **Per-set exercise data:** `activity_exercise_set` (rebuilt from the archived Garmin
  `exerciseSets` responses; HIIT / strength only).
- **Athlete input:** `note`, `goal`, `duration_goal`, `bouldering_goal`, `planned_workout`,
  `planned_workout_step`, `planned_race`, `shoe`, `athlete_default_shoe`, `bike`, `athlete_default_bike`, `bike_tire`,
  `bike_tire_install`, `blood_test_result`, `dexa_scan_result`,
  `kaya_climb_note`.
- **Durable overrides:** `activity_sport_override`, `activity_trim_override`,
  `activity_merge_override`, `bouldering_route_status_override`, `bouldering_manual_route`,
  `kaya_dismissed_effort`.
- **Kaya logbook:** `kaya_session`, `kaya_ascent`, `kaya_attempt`, `kaya_unsent_climb`.
- **Config and auth:** `athlete`, `athlete_*_config`, `share_link`, `auth_login_attempt`,
  `oauth_client`, `oauth_authorization_code`, `oauth_token`.

## Ingestion

### Adapters

Each source is one adapter implementing the `SourceAdapter` protocol (`health_check`,
`authenticate`, `list_changed`, `fetch_raw`, `parse`). When a vendor changes something, the fix
stays inside its adapter; a vendor change that seems to require a schema or API change means the
abstraction leaked.

| Adapter | Mode | What it brings |
|---|---|---|
| `garmin_connect` | Scheduled, incremental (rolling window) | Activity FIT files; daily summary, sleep (sessions and stages), HRV, training readiness, training status/VO2max/heat-altitude acclimation, hydration, race predictions, lactate threshold, stress and per-minute body battery; cloud-side activity names. |
| `garmin_export` | Manual import (`.zip` or folder) | Full history from Garmin's "Export your data" archive: every FIT file at any depth (including nested zips) and the ~24 wellness JSON report kinds through one generic parser. |
| `strava_export` | Manual import | Strava's export archive: FIT files go through the shared dispatch, GPX/TCX through their own parsers, with `activities.csv` totals and sport classification overlaid. |
| `apple_health_export` | Manual import | Blood pressure, plus weight/BMI/body fat from before a smart scale existed. The whole `export.xml` is archived once and stream-parsed. |
| `eufy` | Scheduled | Body composition from a Eufy smart scale (weight, body fat, muscle and bone mass, water, BMR, visceral fat, metabolic age, protein, BMI). |
| `kaya` | Scheduled | Route-level bouldering logbook (sends, attempts, route names and grades) from the Kaya app, merged into the watch's bouldering sessions. |
| `fit_folder` | Manual or polling watcher | Any folder of FIT files; also the offline test harness for every other adapter. |

Garmin and Kaya are reached through unofficial clients (the `garminconnect` package and Kaya's
private GraphQL API), so both are treated as fragile: rate limited, abort-on-429, never
auto-login.

### One dispatch for every FIT file

Every FIT file, whatever adapter found it, goes through `ingest_dispatch.ingest_fit_bytes`: archive
once, try the activity parser (`fit/parser.py`), fall back to the health parser
(`health/fit_parser.py`). No adapter has its own FIT parser. Health JSON is parsed by
`health/json_parser.py` (one generic flattener plus a few shape-specific parsers), Eufy readings by
`health/eufy_parser.py`, GPX and TCX by `gpx/parser.py` and `tcx/parser.py`.

Parsers produce a `CanonicalBatch` or `HealthBatch`: the activity summary, laps, splits, route,
streams and metrics, plus the list of unrecognised fields to register. Activity streams are
written to Parquet; scalars become `activity_metric` rows under namespaced keys
(`fit.session.avg_heart_rate`, `garmin.daily_summary.totalSteps`, ...).

### Merging sources

The same run often arrives several times (watch FIT via Garmin Connect, again inside a Garmin
export, again in a Strava export). `merge/engine.py::is_same_activity` compares start time, sport
family and duration, independent of source, and every decision is logged in `merge_decision`
with human-readable reasons. Merges are inspectable and reversible from the activity page
(split re-parses the archived bytes of one source). For duplicates the matcher missed, the athlete
can merge two activities by hand and pick, field by field, which side wins.

### Year posters

`posters.py` draws four 2667 x 4000 pictures of a year with Pillow: a grid of every GPS trace, a
heatmap around a point (each trace accumulated per colour and added, so overlaps glow), a calendar
and a circular view of the distances. Lines are drawn at three times the size and reduced, so they
are smooth. `POST /posters` inserts a `poster` row and schedules `api/routers/posters.py::
run_poster_job` as a FastAPI background task, so the request returns at once; the job reads the
activities and closes its read transaction **before** drawing (SQLite has one writer, and drawing
takes seconds), writes the PNG under `<data dir>/posters/`, then marks the row `done`. The Year
view polls `GET /posters` every two seconds while one is `queued` or `running`. The job runs in the
`api` process, so a restart loses it: a row still unfinished after 30 minutes is reported
`failed`. The heatmap's default centre is the home address (`athlete_commute_config`), else the
profile's home point, else the middle of the start points, with the smallest radius holding half
of them.

### Durable overrides and rebuild

`sync rebuild` wipes every derived table and replays the raw archive. Activity ids are fresh ULIDs
on every rebuild, so athlete corrections are keyed by something stable (start time, source
external ids, Kaya route ids) and re-applied at the end of every rebuild:

- sport/sub-sport, race flag, commute tag, virtual tag, name, fueling (`activity_sport_override`)
- trimmed start/end (`activity_trim_override`)
- manual cross-source merges (`activity_merge_override`)
- bouldering route status/grade corrections and manually added routes
- Kaya sessions and route notes, which live in their own durable tables

The replay runs in a throwaway shadow database and is swapped into the live one only once it has
succeeded, so a failed or hung rebuild never leaves the app reading half-built data. The shadow is
first seeded with every table the rebuild does not re-derive (athletes, settings, the raw catalog,
shoes and all the override tables above), keeping their row ids, so the re-application step sees
the athlete's corrections exactly as the live database holds them.

### Kaya and Garmin bouldering

Kaya session times are unreliable (often logged after the session), so Kaya sessions are matched
to Garmin bouldering activities by local date. With exactly one Garmin candidate, Kaya supplies
the route list (names, grades, sends and attempts) while Garmin keeps total time, calories, heart
rate and the HR chart; Garmin's own route rows are kept for their timing but superseded for
grades, and efforts Kaya has no record of (coach-set problems, say) are kept as extra routes.
With no candidate, the Kaya session becomes an activity of its own.

## Derived data

All derived data is recomputed from the stored facts, never edited in place.

| Rollup | Grain | Refreshed |
|---|---|---|
| `day_rollup` | athlete × local date: activity totals, sleep | For every date an ingest touched |
| `health_metric_daily_rollup` | athlete × date × metric | Same |
| `period_rollup`, `health_metric_period_rollup` | week (Monday start) and month, rolled up from the daily rows | Same |
| `fitness_daily_rollup` | Fitness (CTL, 42-day), Fatigue (ATL, 7-day) and Form (TSB) from daily training load | Full history on every relevant ingest |
| `performance_daily_rollup` | Rolling VDOT, race predictions, threshold paces and heart rates, max HR | Full history on every relevant ingest |
| `insight` | Rules-based records and flags per athlete | After every sync |

Every ingest path accumulates the local dates it touched and refreshes each once at the end,
bounded by dates, not files. `local_date` is the activity's own local calendar date (UTC start
plus its recorded offset).

Per-activity enrichments are computed once and cached as metrics: VDOT, grade-adjusted pace
(Minetti cost-of-running model), pace bands, transport-mode detection, weather (Open-Meteo
archive, raw response archived), and location names (reverse geocoding, cached).

## Analytics

The analytics are computed from your own data and shown next to, never blended with, Garmin's
own numbers:

- **Fitness & Form:** Coggan/Banister CTL/ATL/TSB over daily training load.
- **VO2max and race predictions:** a 42-day trailing maximum of the Daniels–Gilbert VDOT, inverted
  into 5K/10K/half/marathon times by bisection.
- **Threshold paces and heart rates:** aerobic (73% VO2max) and lactate (88%) thresholds from the
  same model; threshold HR is the median HR of runs near threshold pace, falling back to a
  fraction of max HR.
- **Pace/HR zones:** five zones built from your best race VDOT (two years) and max HR, each HR
  range taken from the real runs that fell in that pace band.
- **Performance curve:** the best sustained pace, grade-adjusted pace or heart rate for every
  duration from 1 s to 2 h across a date range (vectorised two-pointer sliding window over the
  Parquet streams, gap-aware).
- **Race readiness:** recency-weighted weekly volume and long-run compliance against targets for
  the next scheduled race, plus a week-by-week backtest.
- **Eddington number, PR progress, pace trends, training bands:** computed in the browser from the
  full running history.
- **Insights:** deterministic rules (`insights/`) for records over 30/90/180 days, the year and
  12 months (longest, fastest, most climbing, most calories, earliest/latest start, hottest and
  coldest, fastest/slowest start and finish, most negative km splits, per sport), personal bests
  per distance, streaks, load spikes and resting-HR or
  sleep-score anomalies. The activity page computes the same rules bounded to that activity's own
  date, so an old activity never sees later results. The start, finish and negative-km-split
  records need paces from the stream, so those are computed once per run or ride at import
  (`run_pacing.py`, incremental: an activity is re-read only when its stream or trim changes)
  rather than per request. Runs, rides and bouldering sessions each get their own activity
  insights: a ride is only ever compared with rides, with its own wording ("Longest ride",
  "Fastest average speed", a ride streak) and its cadence in rpm. A run or ride record needs at
  least three activities of the same sport with a value in the period it claims, checked on the
  widest period it holds over, so a sparse month never yields "the longest of one".
- **Insights page:** a Running/Cycling switch (default from Settings -> Personalize) picks the
  sport every tab describes; runs are only compared with runs and rides with rides. Rides get
  power trends (each ride's best 20 minutes and the 90-day FTP, speed as the fallback for rides
  without power), PR progress by average power, power training bands (`pace_bands.py`, precomputed like
  the pace bands, from the power stream), HR zones with the speed held in each (`pace_hr_zones.py::compute_ride_hr_zones`),
  speed and power curves (`performance_curve.py`), a rides Eddington number, and FTP, FTP/kg,
  Critical Power and VO2max (`ride_power.py`: each ride's best 3-20 minute power stored at
  import, incrementally like run pacing, the figures derived per request over 90 days).
- **Commutes:** an activity can be tagged as a commute (a durable override like the race flag).
  When Settings -> Personalize turns the commute filter on, the Insights page offers an
  "Exclude commutes" toggle: activity lists are filtered client-side and the bands, zones,
  curve and FTP endpoints take `exclude_commutes`. The race predictions, race readiness and
  VO2max rollups (running physiology models) are not filtered.
- **Automatic tags** (`auto_tags.py`): an activity from the athlete's home address to their work
  address (or back; Settings -> Commute, both optional, geocoded once through Nominatim) is tagged as
  a commute, and one with "Zwift" in its title as virtual. Both are re-evaluated after every
  import, rebuild, rename and address change, and a tag the athlete set by hand always wins.
- **Bikes and tires:** a bike is chosen per ride (`activity.bike_id`, durable through
  `activity_sport_override`) or falls back to the most specific dated category default (all cycling,
  road, mountain, gravel, e-bike, eMTB, commute). Front and rear tires are separate records with an
  installation ledger, so each inherits the distance of the rides made while it was on a bike and a
  replacement, swap or retirement never re-charges old rides. A bike may have no tires. All of it is
  computed on read (`bikes.py`); an installed tire at its limit raises a banner and one email.
- **Goals:** a week, month or year holds any number of distance goals and time goals, one per sport
  (plus one for every sport combined), and bouldering goals by grade; the Goals popup lists each
  with its own pace-to-target chart.
- **Comparison:** one sport at a time (`/activities/compare?sport=cycling`, running by default;
  `compareRuns.ts`). Runs read in pace with grade-adjusted pace and per-foot cadence doubled; rides
  read in speed and rpm, with power, and have no GAP or VDOT. The similar-distance suggestion is the
  same whole unit for runs and within 10% for rides.
- **List filters:** the Activities list and the run-comparison search filter on a distance range and
  on the race, virtual and commute tags (`GET /activities` `min_distance_m`/`max_distance_m`/
  `is_race`/`is_virtual`/`is_commute`; each tag is any, only, or none). The list keeps its filters and
  page in the URL query.
- **Virtual activities:** an activity can be tagged as virtual (the same kind of durable override).
  The map explorer shows a "Hide virtual activities" toggle (when any point is tagged; the choice is
  remembered per browser), applied client-side to the `is_virtual` flag that
  `GET /activities/map` returns.
- **Period summaries:** the week view adds a Cycling card (`WeekCyclingStats.tsx`) and the month,
  year and all-time views a Cycling section (`CyclingStats.tsx`), beside Running, rendered only
  when the period has rides. The week's "weekly best FTP" is 95% of that week's best 20-minute
  power (`best_20min_power_w` on the activity list). VO2max, race
  predictions and race readiness are running models (VDOT) and only exist for running.

## Reading handwritten notes

A HIIT or strength activity can carry photos of the athlete's handwritten set notes
(`activity_photo`, originals in the raw archive). With `PERSEVERER_ANTHROPIC_API_KEY` set, a photo
can be read by Claude's vision (`handwriting.py`, the Anthropic SDK): it is resized and stripped of
metadata, sent to the Anthropic API **only when the athlete clicks "Read the handwriting"**, never
automatically, and the result (exercises and sets as written) is stored on the photo as a
suggestion. It runs as a background job with its state on the photo row, no database write is open
across the call, and a failure shows a short message, never the provider's error. The athlete
corrects the list, matches each exercise to the exercise library (`logbookMatch.ts`) and orders
the exercises as done, helped by the order of the sets the watch recorded; the saved list
(`activity_logged_set`) feeds the muscles-worked card. Without a key the photo can still be attached
and the sets typed in.

## Writing back to Garmin

Perseverer writes to one third-party account: Garmin Connect.

- **Planned workouts.** Running workouts are written in a compact text syntax (durations,
  distances, `lap` steps, pace/HR/zone targets, cadence, repeat blocks, inline comments), parsed
  identically by `workout_syntax.py` (server) and `workoutSyntax.ts` (live preview). Yoga and
  bouldering are timed placeholders; HIIT and strength workouts use Garmin's 1,527-exercise
  catalog with sets, reps, weights and rests. A daily job pushes everything due within the next
  7 days; any workout can also be pushed on demand.
- **Copy and paste.** Any planned workout (all sports, with its steps, time, duration and
  comments) or the executed structure of a completed run (converted back to workout syntax) can be
  copied and pasted onto another day. The clipboard is per browser (`workoutClipboard.ts`,
  localStorage); a paste opens a normal editable workout, never a link to the source.
- **Courses.** A GPX route attached to a planned run is archived, summarised for the calendar, and
  pushed to Garmin as a **private** course; if Garmin does not confirm it is private, the course
  is deleted and the push refused.
- **Matching.** A planned workout counts as done when the athlete marks it, or when a recorded
  activity of a compatible sport exists on the same day.

Safety rules for every Garmin call:

- Only a token store is ever loaded. Credentials are used in exactly two human-initiated places
  (`sync auth login` and the Settings login form) and are never stored.
- A **personal API key** (`adapters/garmin_personal_api.py`) is the alternative connection: a
  read-only key from Garmin Connect Web, stored as `personal_api_key.json` in the same token
  directory (so every caller that passes the directory keeps working) and exchanged for a 24 hour
  bearer token once per run, with no refresh and no credential fallback. It sits behind
  `PersonalApiClient`, which answers the same calls as `garminconnect.Garmin` for what the sync
  uses and raises the same exception types, so the adapter, parsers and archive have one path and a
  429 still aborts the run. A stored key wins over a login session; a password login removes it.
  The Personal API has no training readiness, training status, race predictions, lactate
  threshold, exercise sets or sleep stage timeline, and cannot write: those sync steps are skipped
  (`GarminConnectAdapter.supports`), body battery uses the `reports/daily` endpoint, and pushing a
  workout or course raises `PersonalApiReadOnly`.
- Calls are rate limited (minimum interval plus an hourly cap); an HTTP 429 aborts the whole run
  immediately, with no retry anywhere. Garmin's SSO locks accounts that retry.

## REST API

FastAPI under `/api/v1`, 160 endpoints across 24 routers, all scoped to the authenticated athlete.
The full reference is [API.md](API.md), also served by the frontend at `/api-docs.html`.

| Area | Routers |
|---|---|
| Activities | list (filtered by date, sport, name, distance or ids) and detail, streams (DuckDB-downsampled tiers, optional time window), route, laps/splits, workout, context and comparisons, insights, weather, location, sources/merge/split, trim, corrections, climbing routes and notes |
| Calendar | daily rollups, weekly and monthly periods |
| Health | dashboard (logical metrics merged across sources), observations, intraday streams, sleep, blood tests |
| Fitness & performance | fitness rollup, performance rollup, pace/HR zones, VO2max analysis, race readiness, performance curve |
| Planning | planned workouts (incl. recurring, push, routes), planned races, distance/duration/bouldering goals |
| Gear | shoes, bikes and tires, defaults, mileage, alerts |
| Other | notes, insights, weather forecast, settings (credentials, imports, rebuild, jobs), share links, calendar feed, auth |

Conventions: request-time computation is reserved for bounded lookups (one activity, one goal
period, one race); everything list-wide reads rollups. Values the app does not have are `null` or
`available: false`, never fabricated.

## MCP server

The MCP server (`api/mcp_server.py`) is mounted inside the `api` process at `/mcp` (Streamable
HTTP, stateless, so either uvicorn worker can serve any request). Its 86 tools are thin proxies:
each calls the corresponding REST endpoint in-process, so there is one implementation of every
rule. Tools cover reading everything and writing a training plan (planned workouts and races,
goals, notes, blood tests, gear, activity corrections); the workout-syntax grammar is embedded in
the tool descriptions. Settings, credentials and destructive visual-review actions are not exposed.

Clients authenticate with the `X-API-Key` header or through OAuth 2.1 (dynamic client
registration, PKCE, rotating refresh tokens, hashed at rest), so a URL-only connector such as
claude.ai's can sign in with the athlete's normal password on Perseverer's own consent page.

## Authentication and security

- **Credentials:** a password login issuing a JWT, a per-athlete API key (SHA-256 hashed), or the
  deployment's shared API key (for the default athlete). Every request resolves *which* athlete it
  is; nothing is fail-open (no key configured means 503, not public).
- **Brute-force lockout:** five failures in 15 minutes lock a username, stored in SQLite so both
  uvicorn workers share it, with the same response cost as a wrong password.
- **Forgotten passwords:** the login page emails a one-time reset link to the address in the
  athlete's profile (needs SMTP). The link carries a one-hour signed JWT with a `purpose` claim
  and a fingerprint of the current password hash, so it can't be used as a session token and dies
  as soon as the password changes; no reset table is needed. The request endpoint answers the same
  whether or not the account exists, sends after responding, and is rate limited per account
  through the lockout table. Without SMTP, an administrator resets passwords with the CLI.
- **Accounts** are created with the CLI only; there is no self-service signup.
- **Containers:** `api` and `worker` run read-only with `NoNewPrivileges`; every write goes to
  `/data`.
- **Secrets** come from an env file on the server, never the image. Vendor passwords are used once
  to obtain tokens and never stored.
- **Public surfaces** (share pages, calendar feed) are opt-in per token, read only, cache-only for
  paid or rate-limited lookups, and exclude health data.
- **Staleness alerts:** the worker warns (and optionally calls a webhook) when the Garmin sync has
  not succeeded recently or the last full export is old.
- **Dependency audit** (`pip-audit`, `npm audit`) runs in CI on every push.

## Frontend

React 19 + TypeScript (strict) built with Vite; `wouter` for routing, TanStack Query for data,
Recharts for charts, Leaflet with a MapLibre-rendered CARTO vector basemap for maps. An activity's route map can instead
use OpenTopoMap raster tiles (relief and contour lines; Settings -> Personalize, or the switch on
the map), which the GIF export rasterizes the same way as CARTO's.

- **Pages:** calendar (day, week, month, year, all time), activities (the list, and a comparison of
  up to eight runs or rides, resampled onto one distance or moving-time axis in the browser from each
  run's stream), activity detail, fitness, health, map explorer, insights, gear, exercise library,
  settings.
- **Runtime configuration:** `config.js` (API base URL, map key) is written when the frontend
  container starts, or served by the Vite dev server, from `perseverer.env`, never baked into the
  build, so one image works behind any hostname. An empty API URL means the page's own origin.
- **Single origin:** nginx proxies `/api/`, `/mcp`, `/share/` and the OAuth paths to `api`.
- **PWA:** installable, with an offline app shell; the service worker never intercepts API, MCP,
  share or OAuth navigations.
- **Code splitting:** every page except the week and month calendar views is lazy-loaded, as are
  the exercise catalog and the map libraries, keeping the first load small.
- **Personalization:** week start, 12/24-hour time, km or miles, starting page (calendar view, activity list, or the last
  activity imported), light/dark theme.
- **Design system:** each metric has one hue and icon everywhere (`metricStyle.ts`), light and dark
  themes from shared tokens.
- **Lean payloads:** calendar and sleep requests ask the API to omit per-day health rollups and
  sleep stages the screens never read.

## Worker and schedules

All schedules except the email reports (which follow each athlete's own timezone, below) resolve against `PERSEVERER_SCHEDULE_TIMEZONE` (an IANA zone), so wall-clock times
stay correct across daylight saving.

| Job | Default | What it does |
|---|---|---|
| `scheduled_syncs` | every 5 minutes | Runs each **connected source** (Garmin Connect, Eufy, Kaya) whose own time has come on its athlete's local clock (default 04:15, chosen per source in Settings -> External tools, `sync_schedule`), at most once a day (`sync_schedule.last_run_on`, marked before the run so a failure is not retried the same day); then the staleness check, and after Garmin the gear replacement alerts. Garmin can also have a light **new-activity check** every N hours (1 to 24; `sync_schedule.activity_check_hours`, off by default) between the daily runs: it lists the last `PERSEVERER_GARMIN_ACTIVITY_CHECK_WINDOW_DAYS` days (2), downloads only activities not yet archived, skips the per-day endpoints (sleep, HRV, wellness...), and refreshes the rollups only when something new came in; the next check time is set before it runs, a daily run restarts the interval, and a check that errors (a 429 above all) is not retried for 24 hours. One source's or athlete's failure never stops the others. `sync daily-sync` runs every source for every athlete right now (for hosts without the worker). |
| `daily_backup` | 03:30 | `VACUUM INTO` snapshot of SQLite, then rsync of the database, raw archive and Parquet to a backup host over SSH. |
| `daily_workout_push` | 04:45 | Pushes planned workouts (and courses) due within the push window to Garmin, then deletes from the Garmin library the workouts Perseverer sent for days that are already past (in each athlete's own date), so the watch does not fill up. Only Perseverer's own workouts are touched; the local plan keeps its history and only the Garmin id is cleared. `PERSEVERER_PLANNED_WORKOUT_CLEANUP_ENABLED=false` turns the deletion off. |
| `email_reports` | every 15 minutes | Sends each report to whoever's **own local clock** has reached its time (profile timezone, `PERSEVERER_SCHEDULE_TIMEZONE` if unset): the weekly on Sunday 20:00, after re-syncing that athlete's Garmin data, with the week's summary and the coming week's plan; the monthly on the month's last day at 18:00 with the month's totals. Each goes out once per day (`athlete_email_report_config.*_last_sent_on`). |

Long Settings-page operations (sync now, rebuild, bulk import) run as FastAPI background tasks in
the `api` container and are polled through the `ingest_run` table. The bulk import's `.zip` is the
raw request body, streamed to `/data/tmp/uploads` as it arrives: a multipart upload would be
spooled to the container's RAM-backed `/tmp` first, and a full Garmin export is several GB. The
frontend's nginx lifts its body limit for that one route to `PERSEVERER_MAX_UPLOAD_MB` and
streams it through unbuffered. The rest of `/api/` accepts 20 MB (nginx's 1 MB default would reject
activity photos, which the API limits to 15 MB).

## Notifications and sharing

- **Email reports** (opt-in per athlete, SMTP configured per deployment): the finished week's
  totals, each with the previous week's value beside it in smaller type ("42.0 km vs 38.0 km last
  week"), the Week view's load/fitness/fatigue/form/ramp, planned-workout compliance and
  Running and Cycling sections (totals against the previous week, fastest pace or speed, all-time
  PRs set that week, 12-week distance bars; `email_week_stats.py`), the per-sport split, daily distance/steps/sleep bars, each run with highlights, the week before for
  comparison, the coming week day by day with forecast and planned workouts, notes, and upcoming
  races. The monthly email likewise mirrors the Month view (`email_month_stats.py`): stats against
  the previous month and the same month last year, activities by type, fitness and form, Running and
  Cycling sections with records and weekly distance bars, and wellness averages. HTML is email-client-safe (inline styles, pixel widths) with a plaintext twin.
- **Share links:** a token gives read-only public access to one activity or one period,
  server-rendered to mirror the app's own pages (stats, charts with hover, route map with
  playback, splits), without health data.
- **Calendar feed:** an iCalendar URL of planned workouts and races for Google Calendar or any
  subscriber.

## Multiple athletes

Every table and query is scoped by `athlete_id`. A second athlete needs only a row, credentials
and their own vendor logins; each athlete has their own Garmin and Kaya token store and Eufy
config, and every worker job loops over all athletes.

### Coaches

An athlete can choose another athlete as coach (`coach_link`, one coach each, dropped by either
side). The coach views the athlete's data by sending `X-Act-As: <athlete id>`; `require_api_key`
(`api/dependencies.py`) then returns the **coachee's** id, so every router, already scoped by the
athlete it receives, answers for the coachee with no per-endpoint change. The real caller stays on
`request.state.actor_id` (`get_actor_id`), used to sign a coach's comments. What a coach may *write*
is an allowlist in the same file (`coach_may`): notes and planned workouts, minus the actions on the
athlete's own Garmin account and training log; everything else that is not a read, and the reads of
the API key and calendar feed settings, is refused. New write endpoints are therefore closed to
coaches until added there. The frontend keeps the viewed athlete in `localStorage`
(`api/client.ts`, `useActingAs.ts`), re-keys the app on a switch so no data of the other athlete
lingers, hides Settings while viewing, and shows a banner; a `403` saying the caller is no longer
the coach drops it back to the coach's own view. The coach endpoints themselves are never sent the
header.

## Performance

- Dashboards read rollups; request-time computation is bounded to one item.
- Child tables are indexed on their parent id (`lap`, `split`, workout steps) as well as on their
  athlete-scoped unique key; every new access pattern is checked with `EXPLAIN QUERY PLAN`
  against real data.
- Stream downsampling is one DuckDB bucket-averaging statement per request, sized to the
  requested window.
- Hot numeric paths (performance curve, grade-adjusted distance) are vectorised with NumPy.
- The frontend fetches a long daily series once and windows it client-side; navigation needs no
  further requests.

## Configuration

Everything deployment-specific is in one file, `perseverer.env` (template:
`perseverer.env.example`): the public URL, secrets, time zone, image location, host data
directory, ports, optional integrations and tuning. It is read by the settings loader
(`config.py`, then real environment variables override it), the Vite dev server, Docker/Podman
Compose (`env_file` plus `--env-file`), the frontend container (`config.js` and the nginx
upstream, rendered at start) and `scripts/install-production.sh`, which renders the Quadlet units
from it and installs it beside them. Every setting has a default in code; the container images
set `PERSEVERER_DATA_DIR=/data` themselves.

## Deployment topology

- **Dev host:** Podman Desktop with Compose for the full stack, or the API under uvicorn and the
  frontend under Vite for day-to-day work.
- **Production server:** rootless Podman with systemd Quadlet units, one unit per container,
  `AutoUpdate=registry` pulling new images from GHCR, behind an existing TLS-terminating reverse
  proxy.
- **Images** are built only in CI (or on the dev host) and pushed to GHCR.

See [DEPLOY.md](DEPLOY.md) for the full procedure.

## Testing and CI

- Python: pytest (about 1,600 tests, real FIT fixtures, fake vendor clients, never the network),
  Ruff lint and format, strict mypy.
- Frontend: Vitest with Testing Library (about 1,000 tests), TypeScript strict, Prettier,
  production build.
- CI jobs: lint, test, frontend, an AVX-masked import smoke test (QEMU CPU model without AVX), a
  full backup → wipe → restore round trip, and image build and push on `main`.

## Repository layout

```
src/perseverer/
  adapters/       one module per data source (+ base protocol)
  fit/ gpx/ tcx/  activity file parsers
  health/         health parsers (FIT, JSON, Eufy, Apple Health) and ingest
  merge/          cross-source matching
  insights/       rules engine
  api/            FastAPI app, routers, schemas, MCP server, DuckDB access
  auth/           passwords, tokens, API keys, OAuth provider, lockout
  db/             schema, engine, seed
  worker/         scheduler entry point
  *.py            domain modules (rollups, fitness, vdot, gap, weather, goals, sharing, ...)
alembic/          migrations
frontend/src/     React app (pages, components, api client, styles, pure logic modules)
docker/           Dockerfiles, nginx config, frontend entrypoint
quadlet/          systemd Quadlet unit templates for production
tests/            pytest suite and fixtures
scripts/          install-production.sh, code generators and maintenance scripts
```

## Design decisions

The choices below shape the codebase; each states what was chosen and why.

**SQLite + Parquet, not a database server.** One file plus columnar side files is portable,
trivially backed up, needs no service to run, and is fast enough for a lifetime of one person's
data when reads go through rollups. Postgres would add an operational dependency for no gain.

**SQLAlchemy Core, not the ORM.** The workload is bulk upserts and aggregate reads; Core keeps SQL
explicit and fast, with the whole schema in one file.

**Naive UTC datetimes.** SQLite and SQLAlchemy drop `tzinfo` on read, so declaring
`timezone=True` would be a lie. Every `DateTime` is naive UTC by convention, and `local_date` is
stored separately, offset-adjusted.

**Content-addressed raw archive with JSON sidecars.** Addressing by SHA-256 makes re-imports free
no-ops; the sidecar (not the SQLite row) is the catalog, so deleting the database loses nothing.

**Generic parsers over bespoke ones.** Garmin's ~24 wellness JSON report kinds share one
flattener (`garmin.export.<report>.<field>`); unknown fields are registered automatically. New
report kinds or firmware fields appear without code changes.

**Independent analytics, shown beside Garmin's.** Fitness/Form, VO2max, thresholds and race
predictions are computed from the athlete's own data with published models, so they are
explainable and survive a vendor change. Garmin's own figures are stored too and shown alongside,
never reconciled.

**Empirical first, formula as fallback.** Max HR, threshold HR and zone HR ranges come from real
data; age-based formulas (Tanaka) only fill the gap for a new athlete, and the response says which
source was used.

**Never auto-login, abort on 429.** Garmin's SSO locks accounts that retry or re-authenticate
often. The client is never handed credentials, so it cannot fall back to them; a 429 ends the run.

**MCP inside the API process, proxying REST.** One deployment unit, one auth gate, one
implementation of every rule. Stateless Streamable HTTP lets the two uvicorn workers share load
without sticky sessions.

**Runtime frontend configuration.** The API base URL is written at container start, so the same
image works under any hostname and behind split-horizon DNS.

**Rollups everywhere.** Recomputing on ingest (bounded by touched dates; full history only for
the cheap fitness and performance models) keeps every page constant-time regardless of history
length.

**Durable overrides keyed by stable identity.** Corrections survive a full rebuild because they
reference start times, source ids or vendor ids, never the regenerated activity id.

**Build once, pull everywhere.** Images are built in CI; the production server only pulls and
restarts, so a deploy is reproducible and the server stays minimal.

**Quadlet over Compose in production.** systemd units give rootless containers restart policies,
boot start, logs and registry auto-update with no extra daemon.

**Deliberately not built.** An LLM narrative layer over insights (the MCP server lets any agent do
this with full context), server-side image export of charts, and self-service signup.
