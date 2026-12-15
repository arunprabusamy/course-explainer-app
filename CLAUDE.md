# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A small Flask app (Flask 3.1) that lists courses, shows a detail page per course, and has a contact form. No database: all data lives in memory in `src/models.py`.

## Commands

Run everything from the repository root (`course-explainer-app/`).

```bash
# Setup
python -m venv venv
venv\Scripts\activate          # Windows  (Unix: source venv/bin/activate)
pip install -r requirements.txt

# Run the app (debug mode) at http://127.0.0.1:5000
python src/app.py

# Tests (unittest, no pytest)
python -m unittest discover -s tests                                  # all
python -m unittest tests.test_app                                     # one file
python -m unittest tests.test_app.AppTestCase.test_contact_page_loads # one test
```

There is no linter or build step configured.

## Architecture

- **Flat imports from `src/`**: `app.py` does `from views import ...` and `views.py` does `from models import ...` (no package). That is why the app must be started as `python src/app.py`, and why `tests/test_app.py` inserts `src/` into `sys.path` before `from app import app`. New test files need the same `sys.path` line.
- **Routing is in `app.py`, logic in `views.py`**: routes are registered with `app.add_url_rule(path, endpoint=..., view_func=...)`, not `@app.route` decorators. Adding a page means a function in `views.py`, a `add_url_rule` line in `app.py` (pass `methods=['GET', 'POST']` for forms), and a template.
- **Routes**:
  - `/` → `index`: renders `index.html` with the `courses` list.
  - `/course/<course_id>` → `course`: `course_id` is a **1-based index** into `models.courses` (`/course/1` is the first course). Out of range returns a plain-text 404. A non-numeric id is not handled: `int()` raises and gives a 500.
  - `/contact` (GET/POST) → `contact`: server-side validation (name required, email regex, address at least 10 chars). On error it re-renders `contact.html` with an `errors` dict plus the submitted values; on success it renders with `success=True` and only `print`s the submission (nothing is stored or sent). Tests assert on the exact error strings, so changing a message means changing the tests.
- **Data**: `Course(title, description, instructor, duration, topics)` objects in the module-level `courses` list. Adding a course = appending to that list; its URL is determined by its position, so reordering changes URLs.
- **Templates**: Jinja2, all extend `src/templates/layout.html`. `{% extends %}` must be the first thing in a child template, because Jinja outputs any text before it. Set page titles with `{% block title %}`.
- **Styles**: in `src/static/css/styles.css`; the design tokens to follow are in `.claude/skills/ui-designer/references/design-system.md`. Pitfalls:
  - `styles.css` has two base layers: later legacy rules for `body`, `header`, `h1` and `.container` override parts of the earlier ones, so check both before changing base styles.
  - `:root` defines only color and shadow variables; the design system's spacing, type and radius tokens are not defined there.
  - Existing media queries are desktop-first (`max-width`), although the design system specifies mobile-first.

## Development Workflow

- After any change, add or update unit tests in `tests/test_app.py` and make sure the whole suite passes.
- **Visual verification with Playwright is mandatory for new features**: start the app (`python src/app.py`), use the Playwright MCP tool against `http://127.0.0.1:5000`, exercise the feature, and save a screenshot to `test-output/` (create it if missing) named like `feature-name-verification-YYYY-MM-DD.png`. The repo has no `.mcp.json`, so the Playwright MCP server must be configured on each machine.

### Project Claude tooling (`.claude/`)

- `/implement_ui_user_story <story>`: design (`ux-design-planner` agent, waits for "Ready for coding.") → implement + unit tests → visual verification. The command and the agent's examples call the verifier `feature-verifier`, but the agent actually defined is **`ui-testing-agent`**; use that name.
- `ui-designer` skill: for styling/layout work; starts the app with its `scripts/run_and_verify.py` and takes a "before" screenshot first. Run the script from the repo root as `python .claude/skills/ui-designer/scripts/run_and_verify.py`; the relative path in SKILL.md doesn't work.
- `/explain_this_file`: explains a file in plain language, pulling context from a Jira ticket (needs a Jira connection).

### CI

`.github/workflows/claude.yml` runs Claude Code when `@claude` is mentioned on issues/PRs; `claude-code-review.yml` reviews every PR using this CLAUDE.md. Neither runs the tests.

## Notes

- The README mentions a `.env` file (FLASK_APP/FLASK_ENV). It is gitignored and not needed when the app is started with `python src/app.py`.
- `test-output/` is **not** in `.gitignore`, so screenshots will show up in `git status`.
