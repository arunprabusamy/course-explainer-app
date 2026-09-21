# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv pip install -r requirements.txt

# Run the app (serves at http://127.0.0.1:5000)
python src/app.py

# Run all tests
python -m unittest discover -s tests

# Run a single test
python -m unittest tests.test_app.AppTestCase.test_index
```

There is no linter or formatter configured in this repo.

## Architecture

Minimal Flask app with a manual routing layer (no blueprints):

- `src/app.py` — creates the `Flask` app and registers routes via `app.add_url_rule`, mapping `/` and `/course/<course_id>` to view functions imported from `views.py`. This is the entry point (`python src/app.py`).
- `src/views.py` — view functions (`index`, `course`) that render templates. `course(course_id)` renders `course.html` but currently only passes `course_id` through — it does not look up a `Course` object from `models.py`, so `course.html`'s references to `course.title`, `course.description`, etc. will not resolve to real data as-is.
- `src/models.py` — plain Python `Course` class plus a hardcoded in-memory `courses` list (no database/ORM). Not currently wired into `views.py`.
- `src/templates/` — Jinja templates, all broken/in-progress; do not copy their patterns as-is:
  - `layout.html` is meant to be the shared base template (`{% block content %}`) but its `<body>` has literal `...existing code...` placeholder text and a block of raw CSS pasted directly into the HTML (duplicating rules that already exist in `styles.css`) before the actual header/nav/footer markup — treat it as corrupted, not a working layout.
  - `index.html` pulls in the base via `{% include 'layout.html' %}` instead of `{% extends %}`, so it inherits `layout.html`'s corrupted content inline rather than using `layout.html`'s `content` block.
  - `course.html` places `{% extends 'layout.html' %}` after its own `<head>` markup rather than as the first line, which is invalid Jinja template inheritance.
  - The three templates use inconsistent inheritance approaches (`include` vs. misplaced `extends`) and neither matches `layout.html`'s intended `block content` design.
- `src/static/css/styles.css` — stylesheet referenced via `url_for('static', ...)`. Also partially duplicated (with different values) inline inside `layout.html`'s body — see above.
- `tests/test_app.py` — uses `unittest` + Flask's `test_client()`. It inserts `src/` onto `sys.path` manually (there's no package structure / `src` layout install), so tests import `app` directly rather than via a package path.

## Repository name

Directory is `course-explainer-app` but is checked out on git branch `starter-template` — treat this as a scaffold-stage project, not a finished app.

## Add Unit tests
- Whenever you add any changes add unit tests and run and make sure the tests pass.