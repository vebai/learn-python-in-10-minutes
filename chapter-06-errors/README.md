# Chapter 6 — Understand Errors and Fix Problems

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Observe handled invalid input and investigate an unhandled TypeError.

## Before you begin

No extra packages. Use an environment that supports interactive input.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Browser-first: use the editor's standard input support; if it cannot accept typed input, use Codespaces or a local terminal.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-06-errors
# Prompt for a salary and handle invalid numeric input.
python safe_salary.py
# Repeat the input exercise with invalid text.
python safe_salary.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

Enter `42000` at the first prompt and press Enter: expect `Monthly salary: £3,500.00`. Run it a second time with `hello`: expect `Please enter a whole number.` Both are normal, handled outcomes.

Then run the separate diagnostic program:

```bash
# Deliberately trigger the unhandled TypeError and inspect the traceback.
python traceback_demo.py
```

Expect a non-zero exit and `TypeError` indicating division of a string by an integer. Identify the source line where `/ 12` is applied and the caller passing `"hello"`. Do not suppress the traceback merely to make the program pass.

## Files

- [`safe_salary.py`](safe_salary.py)
- [`traceback_demo.py`](traceback_demo.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

An input validation message for invalid text and the intentional traceback are expected; unexpected errors in the valid-input case are not.

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-05-modules-objects/README.md) · [Next guide →](../chapter-07-files-json/README.md)
