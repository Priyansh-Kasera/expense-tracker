# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Spendly** is a Flask + SQLite personal expense tracker. The project is structured as a step-by-step workshop where `database/db.py` and several routes in `app.py` are intentionally left as stubs for students to implement.

## Commands

```bash
# Activate virtual environment (required before any python/flask/pytest commands)
source venv/bin/activate

# Run the development server (port 5001)
python app.py

# Run tests
pytest

# Run a single test file
pytest tests/test_db.py

# Run a specific test
pytest tests/test_db.py::test_function_name -v
```

## Architecture

- `app.py` — Flask app entry point. All routes live here. Routes marked "coming in Step N" are stubs.
- `database/db.py` — **Student-implemented** module. Must expose three functions:
  - `get_db()` — returns a SQLite connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`
  - `init_db()` — creates all tables with `CREATE TABLE IF NOT EXISTS`
  - `seed_db()` — inserts sample development data
- `templates/` — Jinja2 templates. `base.html` defines the shared layout (navbar, footer, static asset links). All other templates extend it via `{% extends "base.html" %}`.
- `static/` — `css/style.css` and `js/main.js` served directly.

## Implementation roadmap (workshop steps)

| Step | Topic |
|------|-------|
| 1 | Database setup (`database/db.py`) |
| 2 | Auth — register |
| 3 | Auth — login / logout |
| 4 | Profile page |
| 5–6 | Expense listing / dashboard |
| 7 | Add expense |
| 8 | Edit expense |
| 9 | Delete expense |

Routes for steps 3–9 already exist in `app.py` as placeholders returning plain strings — replace the body when implementing each step.