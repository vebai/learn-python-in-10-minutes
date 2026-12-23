# Chapter 9 — Build Your First Web API with Flask

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Run a local Flask API backed by a separate Chapter 9 SQLite database and inspect responses.

## Before you begin

Use a local terminal or Codespaces (a simple console-only playground is not enough). Activate the virtual environment if local; Flask must be installed. The chapter uses its own `employees.db`; no copy from Chapter 8 is needed.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Use only your own local/private forwarded lab address. Do not expose Flask's development server publicly. Run initialization before starting the server.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-09-flask
# Install Flask into the active local environment if not already installed.
python -m pip install -r ../requirements.txt
# Create and seed the Chapter 9 database if the records are absent.
python init_db.py
# Start the Flask development server; keep this terminal open.
python app.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

When Flask is running, open the following paths at the server address shown. On your own computer use `http://127.0.0.1:5000`; in Codespaces, open the **Ports** tab for port 5000, keep visibility private and use its forwarded address instead.

| Path | Expected evidence on a fresh database |
|---|---|
| `/` | HTTP 200; Employee Directory API |
| `/employees` | HTTP 200; JSON array of three employees |
| `/employees/1` | HTTP 200; Alice, IT, salary 42000 |
| `/employees/9999` | HTTP 404; `{"error":"Employee not found"}` |

Keep the server running. In a **second terminal**, open the repository root, activate the same virtual environment if local, then run:

```bash
# Enter the directory containing this server's database.
cd chapter-09-flask
# Update Alice's department in the existing database.
python update_employee.py
```

Refresh `/employees/1`: expect Engineering, proving the API reads current stored data. Stop the server with **Ctrl+C** in the first terminal. The earlier files `app_first_route.py` and `app_employees_only.py` implement fewer routes. Run them one at a time **instead of** `app.py`, stopping each server before starting another.

## Files

- [`init_db.py`](init_db.py)
- [`app.py`](app.py)
- [`app_first_route.py`](app_first_route.py)
- [`app_employees_only.py`](app_employees_only.py)
- [`update_employee.py`](update_employee.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Flask is missing, check the active interpreter and install Flask in that environment. If port 5000 is busy, stop the earlier lab server or run `python -m flask --app app run --port 5001` from this same folder (choose an unused port); use that port in the browser or Codespaces Ports tab. If SQLite reports a missing table, stop the server and run `init_db.py` from this chapter folder.

After stopping both terminals' lab work, keep the database for review or back it up before deleting only the generated lab database. Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-08-sqlite/README.md) · [Next guide →](../chapter-10-ai/README.md)
