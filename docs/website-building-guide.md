# Guide: Build a Working Equipment-Loans Website

This guide describes a practical way to turn this repository into a usable website with a Python REST API and a browser frontend built with HTML, CSS, and JavaScript. It uses FastAPI in the examples; the same separation of concerns works with other Python web frameworks.

## 1. Decide what "working" means

Start with a small end-to-end feature, not a large collection of screens. A good first release lets a visitor:

1. See available equipment.
2. View an item's details.
3. Request to borrow an available item for a date range.
4. See a clear success or error message.

Write down the rules before implementing them. For example: when is an item considered available, can a person have more than one active loan, and who can approve or return a loan? Make the API enforce these rules; hiding a button in the browser is not enforcement.

## 2. Use a simple architecture

Keep the responsibilities distinct:

- **HTML** provides meaningful page structure and form controls.
- **CSS** controls layout, colors, and responsive presentation.
- **JavaScript** loads data, submits forms, and updates the page.
- **Python REST API** validates requests, applies loan rules, and reads or writes data.
- **Database** persists equipment, users, and loan records.

For the first version, serve the frontend and API from the same FastAPI application and origin. This avoids unnecessary cross-origin (CORS) setup. A browser page should call the API with `fetch()`; it should not connect directly to the database.

Suggested layout:

```text
src/
  app/
    main.py
    api/
      equipment.py
      loans.py
    models/
    schemas/
    services/
static/
  index.html
  css/
    styles.css
  js/
    app.js
tests/
  test_equipment.py
  test_loans.py
```

Treat this as a proposed layout; adapt it to the code already in the repository as the project grows.

## 3. Set up Python and run the API

Use a supported Python version and a virtual environment. In PowerShell, from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create `src/app/main.py` with the smallest application and serve the static directory:

```python
from pathlib import Path

from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

app = FastAPI(title="Equipment Loans API")

static_dir = Path(__file__).resolve().parents[2] / "static"
app.mount("/", StaticFiles(directory=static_dir, html=True), name="static")
```

Run it from the repository root:

```powershell
python -m uvicorn app.main:app --app-dir src --reload
```

Open `http://127.0.0.1:8000/` for the site and `http://127.0.0.1:8000/docs` to explore FastAPI's interactive API documentation. Add API routers before mounting static files, so the static mount does not intercept API paths.

## 4. Design the API around resources

Use nouns for resource paths, JSON for request and response bodies, and appropriate HTTP methods and status codes. Start with a contract such as:

| Method | Path | Purpose | Typical response |
|---|---|---|---|
| `GET` | `/api/equipment` | List equipment, optionally filtered by availability | `200` and a JSON array |
| `GET` | `/api/equipment/{equipment_id}` | Get one item's details | `200`, or `404` |
| `POST` | `/api/loans` | Request an item for a date range | `201`, or a validation/conflict error |
| `GET` | `/api/loans` | List the signed-in user's loans | `200` and a JSON array |

Use consistent field names and document them. Example loan request:

```json
{
  "equipment_id": 12,
  "start_date": "2027-01-10",
  "end_date": "2027-01-12"
}
```

Validate input at the API boundary: required fields, valid dates, and `end_date` not before `start_date`. Return useful errors with the correct status (for example `422` for invalid input, `404` for a missing item, and `409` for an item that is no longer available). Do not return a success response when the operation failed.

Keep route handlers small. Put loan rules in a service or domain function that can be tested independently. Check availability and create a loan in a transaction, and add an appropriate database constraint, locking, or isolation strategy so simultaneous requests cannot both reserve the same item for overlapping dates.

## 5. Persist data

Define the records and relationships before building forms:

- **Equipment:** name, description, category, condition, and whether it can be loaned.
- **User:** identity and account status (when accounts are in scope).
- **Loan:** equipment, borrower, start and end dates, status, and timestamps.

Use a database rather than in-memory lists; in-memory data disappears when the server restarts. SQLite is useful for local development and a small prototype. Choose a production database such as PostgreSQL before real users depend on the service. Add schema migrations so database changes can be applied safely. Store a loan's status explicitly (for example requested, approved, active, returned, cancelled) and define which transitions are allowed.

## 6. Build the browser interface

Start with semantic HTML: headings, navigation, labeled form fields, buttons, and visible status messages. Keep scripts and styles in their own files. Add responsive CSS so the catalog and forms remain usable on narrow screens.

In JavaScript, check the response status before using the response body and show loading, empty, success, and error states:

```javascript
async function loadEquipment() {
  const response = await fetch("/api/equipment");
  if (!response.ok) {
    throw new Error(`Could not load equipment (${response.status})`);
  }
  return response.json();
}
```

Call the function from the page, render returned data using safe DOM APIs such as `textContent`, and handle failures with a visible message. Avoid inserting user-controlled values through `innerHTML`. For a loan form, disable repeat submission while the request is in progress, send JSON with the appropriate `Content-Type`, and explain API validation errors next to the form.

## 7. Add authentication and permissions deliberately

If borrowers need accounts or staff need approval controls, add authentication before exposing personal loan records or staff actions. Require authentication on private API routes and enforce roles/ownership on the server for every request. Never treat a hidden frontend button as access control. Use a well-maintained authentication approach, hash passwords with a dedicated password-hashing library, protect cookie-based sessions against CSRF, and use HTTPS in production. Do not store passwords or secret keys in source code.

## 8. Test the behavior

Test the API independently from the browser, then test the core user journey end to end. At minimum, verify:

- Equipment can be listed and a missing item returns `404`.
- Invalid or reversed date ranges are rejected.
- A valid loan request is persisted and returned with the expected status.
- Overlapping requests for unavailable equipment cannot both succeed.
- A user cannot read or change another user's loan.
- The frontend shows both API errors and successful submissions clearly.

Use FastAPI's test client with a temporary test database for API tests. Keep test data isolated so tests do not alter development or real records.

## 9. Prepare to operate it

Before putting the site online:

- Configure production settings and secrets through the hosting environment, not committed files.
- Use HTTPS, restrict allowed origins if frontend and API are hosted separately, and configure trusted hosts as appropriate.
- Apply database migrations and establish backups with a tested restore process.
- Log useful operational errors without logging passwords, tokens, or unnecessary personal data.
- Add health monitoring and a way to see application errors.
- Run tests and review dependency updates before each release.

Run the app locally with the reload server during development only. For production, use the hosting platform's recommended ASGI process setup and follow its guidance for workers, timeouts, database connections, and static assets.

## 10. Build in small milestones

1. **Foundation:** create the FastAPI app, serve a static page, and confirm the local run instructions work.
2. **Catalog:** add the equipment model, `GET /api/equipment`, and a page that renders catalog results.
3. **Loan request:** add validation, persistence, the loan form, and tests for success and conflicts.
4. **Accounts and staff:** add sign-in and authorization only when required by the product rules.
5. **Operations:** configure production hosting, migrations, HTTPS, backups, and monitoring.

At the end of each milestone, run the app from a clean setup and verify the corresponding user journey in a browser. Keep the README updated with prerequisites, setup commands, how to run tests, and where to find API documentation.

