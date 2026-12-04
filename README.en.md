# SF6 Fighter Karte

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

A web app (Flask / SQLite) that records Street Fighter 6 "battle tendencies over the last 100 matches" and diagnoses a player's habits with rules.

## Highlights

- **Validation**: regex and whitelists, plus a cross-field check that the 7 drive gauge items add up to about 100%
- **Classes**: view (`app.py`), data (`Fighter`), SQL (`FighterDAO`), validation (`FighterValidator`) and diagnosis (`Diagnosis`) are separate
- SQL uses placeholders only; delete is POST-only; redirect after saving

## Getting started

```bash
pip install flask
python3 init_db.py   # first time only
python3 app.py       # http://localhost:5005
```

On Windows, use `py` instead of `python3`.
