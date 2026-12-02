# Database (PostgreSQL)

One table, `shopper_screen_events`: one row per shopper visit to a screen's viewing zone, written by the
CV pipeline and read by the dashboard.

| File | What it is |
|---|---|
| `schema.sql` | The `shopper_screen_events` table and its indexes. Same as `db/init/01_schema.sql`, which Docker loads on first start. |

```bash
psql -v ON_ERROR_STOP=1 -d rmi -f schema.sql
```

## `shopper_screen_events`

| Column | Type | Meaning |
|---|---|---|
| `event_id` | `UUID` (PK, default `gen_random_uuid()`) | One visit to a screen's zone |
| `camera_id` | `VARCHAR` | Camera that saw the visit |
| `screen_id` | `VARCHAR` | Ad screen the visit belongs to |
| `track_id` | `VARCHAR(128)` | Tracker ID of the shopper (no identity, face or image) |
| `entry_timestamp` / `exit_timestamp` | `TIMESTAMPTZ` | When the shopper entered and left the ≤ 4 m zone |
| `dwell_time_seconds` | `DOUBLE PRECISION` | Time spent in the zone |
| `exposure_event` | `BOOLEAN` | `true` if the shopper faced the screen (±60°) for ≥ 1 s in a row |

Indexes on `camera_id`, `screen_id` and `entry_timestamp` cover the dashboard's filters.
Foot traffic, exposure events (SEI), exposure rate and median dwell per screen-hour are computed in
queries (see `db/QUERIES.md` and `web/src/lib/data/postgres.ts`).

## Privacy (PDPA)

No images, faces or names are stored: only track IDs, timestamps, dwell time and the exposure flag.
