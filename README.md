# Dr. Corrigan Physics Course Planner

Open `index.html` (GitHub Pages). Pick a course in the header menu, or link straight to one with `?course=<id>`.

## Courses
Courses are listed in the `COURSES` array near the top of the script in `index.html`:

| id | Synced to | Starting data |
|---|---|---|
| `1E03-W27` | Supabase plan `McMaster_Physics_1D03_F26` | `plans/physics-1e03-W27.json` |
| `1D03-F27` | none (archive, read-only) | `plans/physics-1d03-F27.json` |
| `3YR` | none (this browser only) until a Supabase plan id is set | blank template |

To add a course, add a line to `COURSES` and (optionally) a JSON file in `plans/`.
To sync a course, create its plan row in Supabase and put the id in `planId`.

## Supabase keep-alive
`.github/workflows/supabase-keepalive.yml` pings Supabase every 3 days so the free project doesn't pause.
Run it once by hand from the Actions tab to check it. GitHub turns scheduled workflows off after 60 days without commits; re-enable from the Actions tab if that happens.
