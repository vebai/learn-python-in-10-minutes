# Chapter 5 — Use Modules and Understand Objects

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Create employee objects and import a date from Python's standard library.

## Before you begin

No extra packages. The displayed date depends on your environment.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: run the full file where the standard `datetime` module is supported.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-05-modules-objects
# Instantiate Employee objects and print the directory with today's date.
python modules_and_objects.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

The first line begins with `Directory as of` followed by today's date in YYYY-MM-DD form. The remaining lines are:

```text
Alice: IT
Sam: Finance
Priya: IT
```

Modify a department in a practice copy and verify the output. Do not expect the sample date from the book to remain fixed.

## Files

- [`modules_and_objects.py`](modules_and_objects.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-04-functions/README.md) · [Next guide →](../chapter-06-errors/README.md)
