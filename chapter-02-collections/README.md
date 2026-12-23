# Chapter 2 — Organise Data with Collections

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Update a dictionary inside a list, append a new employee, and traverse the collection.

## Before you begin

No extra packages; the script defines its own employee records.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: copy the full script into your Python editor, then run in a fresh session.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-02-collections
# Change an employee's department, append another employee and display the updated list.
python directory.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

```text
Employee count: 3
Employee count: 4
Alice: Engineering
Sam: Finance
Priya: IT
David: HR
```

Notice that updating Alice changes a field but does not add a record; appending David increases the count.

## Files

- [`directory.py`](directory.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-01-data/README.md) · [Next guide →](../chapter-03-decisions/README.md)
