# Chapter 4 — Write Reusable Functions

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Define and call reusable functions; handle a search that finds no employee.

## Before you begin

No extra packages.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: copy the full program so both definitions are available before the calls.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-04-functions
# Call salary and employee-search functions and inspect the returned results.
python salary_functions.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

```text
Alice's monthly salary: £3,500.00
David is not in the directory
```

The search returns a matching dictionary or `None`. Change the missing name to Sam in a practice copy and inspect how the conditional behaves.

## Files

- [`salary_functions.py`](salary_functions.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-03-decisions/README.md) · [Next guide →](../chapter-05-modules-objects/README.md)
