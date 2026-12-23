# Chapter 1 — Store and Work with Data

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Represent employee data using strings and numbers, calculate a monthly salary and format currency.

## Before you begin

No extra packages or files.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: copy the full script into the book's Python editor and run it. The local alternative below executes the identical file.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-01-data
# Calculate and display the employee's annual and monthly salary.
python salary.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

```text
Employee: Alice
Annual salary: £42,000.00
Monthly salary: £3,500.00
```

Change the annual salary to 48000 in a practice copy; expect £4,000.00 monthly.

## Files

- [`salary.py`](salary.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../quick-start/README.md) · [Next guide →](../chapter-02-collections/README.md)
