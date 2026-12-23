# Chapter 10 — Build Your First AI Model with Python

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Train a small decision tree on the built-in Iris dataset, measure held-out accuracy and predict a species.

## Before you begin

Use Codespaces or a local Python environment with scikit-learn installed. No AWS, GPU or external dataset download is required by the example.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

The browser Codespace already installs scikit-learn; skip the install command there if the package is ready.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-10-ai
# Install the Chapter 10 dependency if not already installed.
python -m pip install scikit-learn
# Train a decision tree, evaluate the held-out data and predict a species.
python first_ai_model.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

Expect `Accuracy:` followed by a decimal from 0.00 to 1.00 and `Predicted species: setosa` for the supplied measurements. Accuracy measures performance on held-out Iris test records, not certainty for an individual prediction. In the local validation run with scikit-learn 1.8.0, the accuracy was 0.98. The seeded split and model support reproducibility; dependency versions can affect the score. Do not treat this teaching model as suitable for a real decision without further validation.

## Files

- [`first_ai_model.py`](first_ai_model.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If `sklearn` is missing, check you installed `scikit-learn` using the same interpreter that runs the program.

Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-09-flask/README.md) · [Optional AWS bonus →](../bonus-aws-s3/README.md)
