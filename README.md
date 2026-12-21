# DNSC e-Clearance Hub

IT312 Integrative Programming and Technologies: Final Project (Track A, individual).
One system that collects clearance records from the Registrar (JSON API), Library (XML) and
Accounting (CSV), computes one clearance status per student, and serves it through a secured REST API.

> All data in this project is synthetic. No real student records.

## Status

| Part | What | State |
|---|---|---|
| 0 | Repo setup, config, secrets handling | done |
| 1 | Data findings and decisions (`docs/01_...md`) | done |
| 2 | Design pack: solution design, mapping spec, API spec | done (Claude Doc) |
| 3 | Database and common schema (`hub/schema.sql`) | done |
| 4 | Registrar API client and masterlist sync (R5) | done |
| 5 | Signed-file verification (R14) | done |
| 6 | Importers and reject log (R9) | done |
| 7 | Clearance status engine | done |
| 8 | Automation script (R1) and daily HOLD summary (R2) | done |
| 9 | Holidays and deadline service (R6) | done |
| 10 | Hub REST API and input validation (R7, R11): endpoints 1-7 and 9 | done |
| 11 | Login, roles and security (R12, R13, R17 security evidence) | done |
| 12 | Reports and masking (R10, R16) | done |
| 13 | Web client and QR clearance slip (R8, R4, R15) | done |
| 14 | Tests and the test report (R17) | done |
| 15 | Rater evaluation tools (R18) | done |
| 16 | Final checklist, demo script, screenshots | done |

**Start here for demo day and submission: [`docs/FINAL_CHECKLIST.md`](docs/FINAL_CHECKLIST.md)**

```bash
python tools/make_test_report.py              # runs every test and writes docs/test_report.md (Appendix G)
python tools/evaluation.py init --own-set B   # templates for the 30-rater evaluation; then `check` and `summary` (Appendices A, D)
python tools/make_screenshots.py              # the user-guide screenshots (Appendix H)
python tools/scan_secrets.py                  # run before every push and before you submit
```

## Setup

Requires Python 3.10 or newer.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# macOS / Linux:       source .venv/bin/activate
pip install -r requirements.txt
```

Create your own `.env` (it is ignored by Git):

```bash
cp .env.example .env          # Windows: copy .env.example .env
```

Open `.env` and replace every `change-me...` value with your own secret. Generate one with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Use a different value for each secret. The app refuses to start with placeholder, empty or short secrets.

### Environment variables (names only)

| Name | Purpose |
|---|---|
| `HUB_ENV` | `development`, `test` or `production` |
| `HUB_SECRET_KEY` | secret, signs login tokens |
| `MANIFEST_HMAC_KEY` | secret, verifies import-file manifests |
| `SLIP_HMAC_KEY` | secret, signs clearance slips |
| `REGISTRAR_API_KEY` | secret, key for the Registrar API |
| `DATABASE_PATH`, `DROP_FOLDER`, `ARCHIVE_FOLDER`, `LOG_FOLDER`, `REJECTED_FOLDER`, `REPORT_FOLDER` | file locations |
| `DROP_FILE_SETTLE_SECONDS` | skip drop-folder files changed in the last N seconds (still being written) |
| `REGISTRAR_API_URL`, `HOLIDAYS_API_URL` | external APIs |
| `HTTP_TIMEOUT_SECONDS`, `HTTP_MAX_RETRIES` | API client behaviour |
| `LOGIN_MAX_FAILURES`, `LOGIN_LOCKOUT_MINUTES`, `LOGIN_MAX_FAILURES_PER_IP` | sign-in lockout limits |
| `TRUST_PROXY_HEADERS` | `true` only behind a reverse proxy you control |
| `CURRENT_TERM`, `CLEARANCE_WORKING_DAYS`, `TOKEN_TTL_MINUTES` | business rules |
| `MANIFEST_MAX_AGE_DAYS` | reject import files older than this (0 = no limit) |

## Run

Create the database:

```bash
python scripts/init_db.py           # add --reset to start over (development only)
```

Start the mock Registrar API (use the same key you put in `.env` as `REGISTRAR_API_KEY`):

```bash
# macOS / Linux
REGISTRAR_API_KEY=your-key python mock_registrar/registrar_mock_api.py
# Windows PowerShell
$env:REGISTRAR_API_KEY="your-key"; python mock_registrar/registrar_mock_api.py
```

Pull the Registrar masterlist into the database (Part 4):

```bash
python scripts/sync_registrar.py
```

Check a drop-folder file the way the importer will (Part 5). It only checks; it imports nothing:

```bash
python scripts/verify_file.py sample_data/drop_folder/accounting_balances_2026-11-20.csv
python scripts/verify_file.py sample_data/tamper_tests/accounting_balances_2026-11-20.csv   # must be REJECTED
```

Sign your own copy of a file with your own key (needed before the demo, see below):

```bash
python tools/sign_manifest.py drop_folder/library_export_2026-11-20.xml --source library
```

Import a Library or Accounting file (Part 6). The sync in Part 4 must have run first, because every
record is matched against the Registrar masterlist:

```bash
python scripts/import_file.py drop_folder/library_export_2026-11-20.xml
python scripts/import_file.py drop_folder/accounting_balances_2026-11-20.csv
python scripts/show_rejects.py --run 2      # every rejected record and warning, with the reason
python scripts/show_rejects.py --runs       # the history of all import runs
```

A typical first session with the sample files:

```bash
python scripts/init_db.py
python scripts/sync_registrar.py                       # mock Registrar must be running
cp sample_data/drop_folder/* drop_folder/
python tools/sign_manifest.py drop_folder/library_export_2026-11-20.xml --source library --force --created-at 2026-11-20T22:00:00+08:00
python tools/sign_manifest.py drop_folder/accounting_balances_2026-11-20.csv --source accounting --force --created-at 2026-11-20T22:00:00+08:00
python scripts/import_file.py drop_folder/library_export_2026-11-20.xml      # 25 accepted, 4 rejected
python scripts/import_file.py drop_folder/accounting_balances_2026-11-20.csv # 40 accepted, 2 rejected, 3 warnings
python scripts/import_file.py drop_folder/library_export_2026-11-20.xml      # REPLAYED: rejected
```

Compute the clearance status of every student (Part 7). Run it after the sync and the imports:

```bash
python scripts/compute_status.py                      # prints HOLD / CLEARED counts per office and overall
python scripts/compute_status.py --show 2024-46072    # one student's status and the reason for each office
```

With the sample files you should see: REGISTRAR 1 HOLD, LIBRARY 15 HOLD, ACCOUNTING 21 HOLD,
overall 29 HOLD and 11 CLEARED. Running it again changes nothing.

### Automation: one command does everything (Part 8)

Put the signed export files and their `.manifest.json` files in `drop_folder/`, then:

```bash
python scripts/run_automation.py --dry-run     # check the files only; imports and moves nothing
python scripts/run_automation.py               # the real run
```

One run: syncs the Registrar list, imports every file in `drop_folder/`, recomputes every student's status,
writes a HOLD summary per office to `reports/`, and logs to `logs/automation_YYYYMMDD_HHMMSS.log`.

| What happened to the file | Where it goes |
|---|---|
| Imported | `archive/` (with its manifest, name prefixed by the run time) |
| Untrusted, changed, replayed, unreadable or unsupported | `rejected/` (with a `.reason.txt` saying why) |
| Not ready yet (no manifest, Registrar list missing, database error) | stays in `drop_folder/`, retried next run |
| Changed in the last few seconds (still being written) | skipped this run |

Exit code: 0 all well, 1 something needs a person (see the log), 2 configuration problem, 3 another run is in progress.

### Run it every day (R2)

Linux / macOS (cron), every day at 06:30. The script finds `.env` by itself, wherever it is started from:

```bash
crontab -e
30 6 * * *  /full/path/to/eclearance-hub/.venv/bin/python /full/path/to/eclearance-hub/scripts/run_automation.py >> /full/path/to/eclearance-hub/logs/cron.log 2>&1
```

Windows (Task Scheduler), every day at 06:30. Run this once in Command Prompt:

```bat
schtasks /Create /SC DAILY /ST 06:30 /TN "eClearance Automation" /TR "C:\full\path\eclearance-hub\.venv\Scripts\python.exe C:\full\path\eclearance-hub\scripts\run_automation.py"
schtasks /Run /TN "eClearance Automation"
```

Keep evidence for your documentation: a screenshot of the scheduled task (or the crontab line), and the
log files in `logs/` that were written without you starting them.

The HOLD summaries contain names and student IDs. They are for office staff. Do not post them; use the
masked Registrar report (Part 12) for anything that is shared.

### Set the clearance deadline (Part 9)

The deadline is N working days after a start date, skipping weekends and Philippine holidays from the
Nager.Date API (no key needed). The days are counted from the day after the start date.

```bash
python scripts/set_deadline.py --list-holidays 2026                        # what the API returns (good for a screenshot)
python scripts/set_deadline.py --start 2026-11-23 --working-days 10        # set the deadline for the current term
python scripts/set_deadline.py --show                                      # read it back (no network)
```

If the API is down, the holidays stored by an earlier run are used and the output says `cache`.
If there are none stored either, no deadline is set (exit code 1). Run it once with internet access
before the demo, so the holidays are stored as a fallback for demo day.

### Run the API (Part 10)

Create accounts first (the password is typed at a hidden prompt). Students log in with their student ID;
the student must already be in the Registrar list:

```bash
python scripts/create_user.py --username lib_staff --role staff --office LIBRARY
python scripts/create_user.py --username 2024-46072 --role student --student-id 2024-46072
python scripts/run_server.py                     # http://127.0.0.1:8000/api/v1 (this computer only)
```

Try it (on Windows PowerShell use `curl.exe`, not `curl`, which is a different command there):

```bash
B=http://127.0.0.1:8000/api/v1
curl $B/health
curl -X POST $B/auth/login -H "Content-Type: application/json" -d '{"username":"2024-46072","password":"YOUR PASSWORD"}'
curl $B/clearance/me -H "Authorization: Bearer PASTE_THE_TOKEN_HERE"
curl -X PUT $B/clearance/2024-46072/offices/LIBRARY -H "Authorization: Bearer STAFF_TOKEN" \
     -H "Content-Type: application/json" -d '{"status":"CLEARED","reason":"Fine paid at the counter"}'
```

| Method and path | Who | What |
|---|---|---|
| `GET /health` | anyone | liveness and database check |
| `POST /auth/login` | anyone | username and password in, token out |
| `GET /clearance/me` | student | my status per office and overall |
| `GET /clearance/{student_id}` | staff, or that student | one student's status |
| `PUT /clearance/{student_id}/offices/{office}` | staff of that office | sign off (`CLEARED`) or put a hold (`HOLD`) |
| `DELETE /clearance/{student_id}/offices/{office}` | staff of that office | revoke that decision |
| `GET /offices/{office}/holds?page=&size=` | staff of that office | students on HOLD, paged |
| `GET /deadline` | any logged-in user | the clearance deadline |
| `POST /auth/password` | any logged-in user | change my own password (ends my older tokens) |
| `GET /reports/clearance?format=csv\|json` | Registrar staff | the clearance report with masked student IDs |

Every other call needs `Authorization: Bearer <token>`. Errors always look like
`{"error": {"code": "...", "message": "..."}}`. The server is Flask's built-in one: fine for the classroom demo,
but plain http. For a real deployment use a production WSGI server behind HTTPS (R13).

### The Registrar report (Part 12)

One row per student: masked ID (`2024-***72`), program, year level, the status of each office and the overall status.
Names, e-mail addresses, reasons and amounts are left out, so the file can be posted or sent. CSV and JSON.

```bash
python scripts/export_report.py --format csv                 # writes reports/clearance_report_<date>.csv
python scripts/export_report.py --format json --output for_the_dean.json
curl "$B/reports/clearance?format=csv" -H "Authorization: Bearer REGISTRAR_STAFF_TOKEN"     # the same, over the API
```

Only Registrar staff may download it through the API. The internal per-office HOLD summaries (`reports/hold_summary_*.csv`)
and the holds list keep full student IDs because staff need them to act: do not post those.

### Accounts, passwords and sign-in protection (Part 11)

```bash
python scripts/provision_students.py                      # an account for every student who has none; passwords go to credentials/
python scripts/manage_user.py 2024-46072 --reset-password # forgotten password: a new random one, shown once
python scripts/manage_user.py 2024-46072 --disable        # or --enable, or --unlock (lift a sign-in lockout)
```

- `provision_students.py` writes the one-time initial passwords to `credentials/initial_passwords_*.csv` (readable only
  by you, ignored by Git). **Hand them out, then delete that file.** Students change their password with `POST /auth/password`.
- After 5 failed attempts for a username in 15 minutes the API answers **429** (even for the right password) until the
  window passes. Staff can lift it with `--unlock`.
- Changing or resetting a password ends every token that user already holds.

### HTTPS (R13)

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 30 -subj "/CN=localhost"
python scripts/run_server.py --cert cert.pem --key key.pem      # https://127.0.0.1:8000/api/v1   (curl needs -k for a self-signed certificate)
```

`*.pem` files are ignored by Git. For a real deployment, run the app behind an HTTPS reverse proxy and set
`TRUST_PROXY_HEADERS=true` only if that proxy is yours.

### Before you push and before you submit: scan for secrets

```bash
python tools/scan_secrets.py                  # project files AND the whole Git history
```

A real password, key or token anywhere in the Git history costs 10 points, even in a commit you deleted later.
If it reports something in the history, change that secret everywhere first (it is burnt), then ask your instructor
how to clean the history. Also delete `credentials/*.csv` once the passwords are handed out.

### Where each security requirement lives (R11 to R16)

| Requirement | Where | How to show it |
|---|---|---|
| R11 allow-list validation | `hub/api/validation.py`, `hub/importers/`, `hub/registrar_sync.py` | send a bad value: the API answers 400 and names the field |
| R12 salted hashes, tokens, roles | `hub/security.py`, `hub/users.py`, `hub/api/auth.py` | log in as a student and try a staff endpoint: 403 |
| R13 parameterized SQL, secrets in `.env`, HTTPS | `hub/db.py`, `hub/config.py`, `scripts/run_server.py --cert` | `tests/test_config_and_hygiene.py`; `tools/scan_secrets.py` |
| R14 signed import files | `hub/manifest.py` | `python scripts/verify_file.py sample_data/tamper_tests/...` is REJECTED |
| R15 signed clearance slip | Part 13 | |
| R16 masked IDs (individual: masking only) | `hub/reports.py` | `python scripts/export_report.py --format csv`: no real ID in the file |
| R10 report export (CSV, JSON) | `hub/reports.py`, `GET /reports/clearance` | the same command, or the endpoint |
| R17 security tests | `tests/test_security_evidence.py` (SQL injection, tampered file, wrong role, expired token) | `python -m unittest tests.test_security_evidence -v` |

### The web client and the QR clearance slip (Part 13)

Start the server and open it in a browser (on a phone too, if it can reach your computer):

```bash
python scripts/run_server.py                  # then open  http://127.0.0.1:8000/
```

- **Students** sign in with their student ID, see their status per office with the reason, the deadline, and, once every
  office has cleared them, a **QR clearance slip** (valid 24 hours).
- **Office staff** see the students on hold (sign off, put a hold, revoke), can look a student up, and **check a slip**
  (paste the code, or scan with the camera where the browser supports it). **Registrar staff** also get the report page.
- The page is served by the Hub itself and only talks to `/api/v1` (R8: no direct database access). It has a strict
  Content-Security-Policy, shows all server text as plain text, and keeps the token in `sessionStorage` only.
- `SLIP_HMAC_KEY` must be set in `.env` (different from `HUB_SECRET_KEY`). The QR encoder is built in: no extra package.
- Slip checks: `POST /api/v1/slip/verify` with `{"token": "..."}`. The token goes in the body, never the URL, so it does not
  end up in access logs. `GET /api/v1/slip/me` issues the slip.
- Camera scanning uses the browser's `BarcodeDetector` (Chrome/Edge on Android and desktop) and needs https or localhost.
  It is a convenience; pasting the code always works. It could not be tested in the automated browser.

User-guide screenshots for Appendix H: `python tools/make_screenshots.py` (needs `pip install playwright` and `playwright install chromium`).

### Signed sample files and your own key

The starter-kit files are signed with the instructor's demo key (written in the starter kit's README).
To try them locally, put that key in your own `.env` as `MANIFEST_HMAC_KEY`. Never commit it.
Before the demo, switch to your own key: set a new `MANIFEST_HMAC_KEY`, copy the sample files into
`drop_folder/`, and run `tools/sign_manifest.py` for each file.

### What a file must pass before it is imported (R14)

signature valid, expected fields only, right file name, right source, SHA-256 matches, (optional) not
too old, nonce never used before. Any failure rejects the whole file before a single record is read.

## Test

```bash
python -m unittest discover -s tests -t . -v      # no extra packages needed
# or:  pytest
```

Three tests in `tests/test_manifest.py` (class `InstructorSampleFiles`) check the real signed sample files.
They are skipped unless `MANIFEST_HMAC_KEY` holds the instructor's demo key.

## Project layout

```
hub/                 application code
                       config.py, db.py, schema.sql     settings, SQLite layer, schema
                       registrar_client.py              Registrar API client (retries, errors)
                       registrar_sync.py                validate and store the masterlist
                       manifest.py                      signed-file verification, replay protection
                       importers/                       Library XML and Accounting CSV mappers, import runner
                       status.py                        clearance status rules, recompute, staff sign-off and hold
                       automation.py                    drop-folder run: lock, log, archive/rejected, HOLD summaries
                       holidays.py                      Nager.Date client, holiday cache, deadline calculation
                       security.py, users.py            password hashing, login tokens, user accounts
                       throttle.py                      sign-in lockout after repeated failures
                       reports.py, csvutil.py           masked Registrar report (CSV, JSON), spreadsheet-safe CSV cells
                       qr.py, slips.py                  the QR code generator and the signed clearance slips
                       web/                             the web client (index.html, app.js, style.css), served by the Hub
                       api/                             the Flask REST API (app, validation, auth, errors)
scripts/             command-line entry points (init_db, sync_registrar, verify_file, import_file,
                     show_rejects, compute_status, run_automation, set_deadline, create_user, run_server,
                     provision_students, manage_user, export_report)
tests/               unit tests
docs/                working notes and specs
tools/               helper tools (sign_manifest.py, scan_secrets.py; verify_manifest.py is the starter kit's reference check)
mock_registrar/      mock Registrar API from the starter kit
sample_data/         starter-kit Library and Accounting files, plus the tampered file
drop_folder/         inbox watched by the automation script (contents are not committed)
archive/             imported files move here (not committed)
rejected/            untrusted or unsupported files move here, with a reason (not committed)
reports/             daily HOLD summaries per office (not committed)
logs/                run logs (not committed)
data/                the SQLite database (not committed)
credentials/         generated initial passwords: hand out, then delete (not committed)
```

## Security rules for this repo

- Never commit `.env`, keys, tokens or passwords. A real secret anywhere in the Git history costs 10 points.
- Never commit rater photos or signed sheets (`evaluation/` is ignored): they contain personal data.
- All SQL uses `?` placeholders. A test fails if SQL is built with f-strings or `+`.
