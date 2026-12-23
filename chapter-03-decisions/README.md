# Chapter 3 — Make Decisions and Repeat Work

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Use a condition inside a loop to filter records by department.

## Before you begin

No extra packages; the script creates its own employee list.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: run the full listing in your Python editor, not isolated output lines.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-03-decisions
# Compare each employee's department with IT and print matching salary records.
python filter_employees.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

```text
Employees in IT:
Alice: £42,000.00
Priya: £45,000.00
```

Change the target department to Finance in a practice copy. Expect only Sam (£38,000.00). A department with no matches prints the heading but no employee rows.

## Files

- [`filter_employees.py`](filter_employees.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-02-collections/README.md) · [Next guide →](../chapter-04-functions/README.md)
