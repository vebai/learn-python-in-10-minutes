# Chapter 8 — Store and Query Data with SQLite

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Create and query a SQLite database, update a record and confirm the change survives reconnection.

## Before you begin

Use a writable chapter folder in Codespaces or locally. SQLite is included in Python. A new database is expected on the first run; later runs retain existing records.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

The initial creation and verification must use the same working directory.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-08-sqlite
# Create tables and sample rows if absent; query and update Alice's department.
python employee_database.py
# Open the same database independently and verify the persisted update.
python verify_database.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

On a fresh run, see Alice (IT), Sam (Finance) and Priya (IT) in the database. The update changes Alice to Engineering. `verify_database.py` reopens the database and prints:

```text
Records after reopening:
(1, 'Alice', 'Engineering', 42000)
(2, 'Sam', 'Finance', 38000)
(3, 'Priya', 'IT', 45000)
```

The first query may already show Engineering on a repeat run. `INSERT OR IGNORE` prevents duplicate primary keys; it does not reset edited rows. To repeat from a clean baseline, close all programs and move the chapter's generated `employees.db` to a backup outside the folder, then rerun the creation script.

## Files

- [`employee_database.py`](employee_database.py)
- [`verify_database.py`](verify_database.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If the database or table is missing, confirm the scripts are in the same folder and rerun the creation step. Preserve any data before resetting.

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-07-files-json/README.md) · [Next guide →](../chapter-09-flask/README.md)
