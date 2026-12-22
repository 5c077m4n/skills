---
name: weather-skill
description: Fetch weather data from the open-meteo API and format a compact report
version: 1.0.0
platforms: [linux, macos]
metadata:
  hermes:
    tags: [weather, api, script]
    category: utils
    requires_toolsets: [terminal]
---

# Weather Skill

Pulls daily weather forecasts from the free open-meteo.com API (no API key
required) and prints a compact, human-readable report.

## When to Use

When the user asks about current or upcoming weather, temperature, rain chance,
or wind for a location.

## Choosing the Forecast Horizon

The skill decides how many days to fetch based on the user's question:

| User phrasing                           | `--days` value |
| --------------------------------------- | -------------- |
| "now", "today", "current"               | 1              |
| "tomorrow"                              | 2              |
| "this week", "rest of the week"         | 7              |
| "this weekend"                          | through Sunday |
| "next week"                             | 14             |
| unqualified ("what's the weather in X") | 3              |

## Procedure

Run the script with uv (deps are declared in `pyproject.toml`, first run syncs
the venv):

```bash
uv run --project "$SKILL_DIR" "$SKILL_DIR/scripts/fetch_weather.py" \
  --lat 32.0263 --lon 34.8881 --days 7 --label "New York"
```

- `uv` may not be on PATH; on this host call it by absolute path instead: `/var/lib/hermes/home/tools/uv-*/uv` (glob for the version that exists). Plain `uv` fails with command-not-found and wastes a call.
- Look up the latitude and longitude for the requested location first (or use
  known coordinates for common places).
- `--label` is optional and replaces the raw lat/lon heading in the report.
- The output is plain text, one line per day:
  `<emoji> Www DD/MM: <condition>, <low>° to <high>°C, rain phrase, humidity N%, wind up to N km/h`
  (weekday short name and emoji come from the script itself; zero rain chance
  is phrased as "no rain").

## Pitfalls

- If `uv run` fails on the project's own venv (e.g. interpreter symlink points
  into an unreadable path like /root), deleting the broken `.venv` is the fix:
  the next `uv run` rebuilds it as the hermes user. (Repaired this way once,
  2026-12; plain `uv run --project` works now.)

- Run `date` first and sanity-check the returned day labels against what the
  user calls "today" — in long-lived sessions days pass between turns, and the
  forecast window slides with the server date, so a fetch served on a stale
  anchor answers "tomorrow" with the wrong day. If the user's stated date
  disagrees with the host clock, re-anchor on the user's date before fetching.
- Always pass `--days` explicitly; the default of 3 is a fallback, not a hint.
- Coordinates must be decimal degrees (e.g. 32.0263, not 32°1'35").
- Expand abbreviated place names before geocoding — the user says "k Ono" for
  Kiryat Ono; a raw abbreviation fails coordinate lookup, so map it to the full
  name first.
- open-meteo supports up to 16 forecast days on the free tier.
- If `uv run --project` fails with permission errors on the skill's `.venv`,
  delete `.venv` and rerun — uv rebuilds it fresh; do not work around with
  isolated/cached runs.
- Repo code style (user-enforced): declare global constants with `Final`, and
  put output-formatting logic in an instance method on the data class rather
  than a free function — build per-day lines via a `stringify()`-style method.
