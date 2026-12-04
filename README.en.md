# SF6 Fighter Karte

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

An original "my list" app that records Street Fighter 6's "battle tendencies (average of the last 100 matches)" by hand
and gives a simple rule-based diagnosis.

## Theme

A list where you manually record your own or opponents' play data (the "battle tendencies over the last 100 matches"
shown on the official site, Buckler's Boot Camp). Once the numbers are saved, the app automatically comments on that player's habits.

## Files

| File | Role |
| --- | --- |
| `app.py` | Routing (view). Contains no SQL |
| `fighter.py` | `Fighter` class: a data class holding one database row |
| `fighter_dao.py` | `FighterDAO` class: all SQL lives here |
| `validator.py` | `FighterValidator` class: input validation |
| `diagnosis.py` | `Diagnosis` class: rule-based diagnosis |
| `init_db.py` | Script that builds the database (run once first) |
| `schema.sql` | Table definition |
| `seed.sql` | 20 demo records |
| `templates/` | Pages (Jinja2) |
| `static/css/style.css` | CSS (hand-written, no framework) |

## Getting started

```
# If Flask is not installed
py -m pip install flask

# First time only: create the database
py init_db.py

# Run
py app.py
```

Open <http://localhost:5005> in your browser.

- `py` is the Windows Python launcher; on macOS / Linux use `python3` instead.
- `fighters.db` is created automatically (not tracked by Git).
- To rebuild the data, run `py init_db.py` again.

## Pages

| URL | Content |
| --- | --- |
| `/` | List page; each card shows a summary of the diagnosis |
| `/fighter/<id>` | Detail page with a CSS-only bar chart and the diagnosis |
| `/fighter/new` | New entry form |
| `/fighter/<id>/edit` | Edit form |
| `/fighter/<id>/delete` | Delete (POST only) |

## Design highlights

### Input validation

All validation is done in Python (`validator.py`); no JavaScript is used.

| Type | Target | Rule |
| --- | --- | --- |
| Required | Player name, character | Error if empty |
| Regex | CFN code | `^[0-9]{10}$` exactly 10 half-width digits |
| Regex | Drive gauge % | `^[0-9]{1,3}(\.[0-9]{1,2})?$` up to 2 decimal places |
| Regex | Counts / seconds | `^[0-9]{1,2}(\.[0-9])?$` up to 1 decimal place |
| Whitelist | Character, rank | Rejects tampered `select` values |
| Cross-field | 7 drive gauge items | Total must be about 100% |

The cross-field check is the part I worked on most. Each of the 7 drive gauge usage items can be a valid number
between 0 and 100 on its own, yet if the total isn't 100% there is a typo somewhere. Validating across fields
catches mistakes that per-field checks cannot. (The official site rounds its figures, so 99.0–101.0 is accepted.)

`[0-9]` is used instead of `\d` because `\d` also matches full-width digits (１２３), which would then be stored
in the database as full-width. Only half-width digits are allowed.

On an error the page doesn't redirect: it returns to the form with the input kept, highlights the fields in red
and shows the messages.

### Classes

Each class has one role, so each file does one job.

- `Fighter` … only holds data; properties (getters) return data for the chart.
- `FighterDAO` … runs SQL; SQL is written only in this file.
- `FighterValidator` … input validation, with a private method per check.
- `Diagnosis` … the diagnosis; adding a rule means adding one `if`.

`app.py` only "receives, calls and returns", so it's always clear where to look when SQL or diagnosis rules need fixing.

### Diagnosis

The player's habits are judged by rules from the saved numbers.
For example, if they were thrown more than 1.5 times as often as they threw, it shows
"Gets thrown a lot; work on throw techs". Five rules in total.

### Other details

- Drive gauge usage is shown as a CSS bar chart that just sets `width` in % (no JavaScript).
- SQL values are always passed as placeholders (`?`).
- Deletion accepts POST only, so opening the URL directly never deletes data.
- After creating or updating, the app redirects to prevent duplicate submissions on reload.
