# Optional Bonus — Automate AWS with Python

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Upload the synthetic Employee Directory JSON to a private S3 bucket, verify its size and location, then remove the exact lab object.

> [!WARNING]
> This is the only chapter that requires an AWS account. S3 requests, storage and retained versions can incur charges. Use an authorised, private practice bucket with a dedicated lab key; do not run against a production or shared bucket.

## Before you begin

**Where to run:** your own macOS or Windows terminal, from the repository root, with the configured virtual environment active. You need Python, AWS CLI v2 and an authorised temporary credential session. Create or choose the dedicated private practice bucket using the book's instructions. Disable public access and do not use real employee data.

```bash
# Install the AWS SDK into the active Python environment.
python -m pip install boto3
# Check the account and caller; stop if either is unexpected.
aws sts get-caller-identity
# Check the active credential source and selected Region (masked values).
aws configure list
```

If you use IAM Identity Center, sign in with your approved profile (for example, `aws sso login --profile your-profile`; replace the profile name). Set the same profile for the CLI **and Python** in the current shell: macOS `export AWS_PROFILE=your-profile`, PowerShell `$env:AWS_PROFILE = "your-profile"`, or Command Prompt `set AWS_PROFILE=your-profile`. Confirm the Region using `aws configure list`. Never put access keys in source or commit credentials. [`.env.example`](.env.example) is only a settings reference; these scripts do **not** read it automatically.

## Prepare the input

Create the local synthetic JSON following [Chapter 7](../chapter-07-files-json/README.md) before continuing. From the repository root, choose the command for your operating system:

**macOS / PowerShell**

```bash
# Copy the Chapter 7 JSON to the bonus folder.
cp chapter-07-files-json/employees.json bonus-aws-s3/employees.json
# Enter the bonus folder where the scripts read the local file.
cd bonus-aws-s3
```

**Windows Command Prompt**

```bat
REM Copy the generated JSON to the bonus folder.
copy chapter-07-files-json\employees.json bonus-aws-s3\employees.json
REM Enter the bonus folder.
cd bonus-aws-s3
```

Replace `BUCKET = "your-lab-bucket-name"` in **both** [upload](upload_to_s3.py) and [cleanup](cleanup_s3.py) with your exact practice bucket name. The scripts use the fixed key `python-bonus/employees.json`; `S3_BUCKET_NAME` does not override the constant. Inspect the bucket in the AWS Console first: **stop if the key already contains data you need**. Uploading may overwrite the current object or create a new version.

## Upload and verify

```bash
# Upload the local JSON, read object metadata and compare its size with the local file.
python upload_to_s3.py
```

Expect `Verified s3://YOUR-BUCKET/python-bonus/employees.json` and `Object size: ... bytes`. In the S3 Console, verify the actual bucket, key and size match the printed result. Stop if AWS reports an identity, permission, Region, missing-file or size error. Do not continue with cleanup until you understand what was created.

## Cleanup and verify separately

After recording the successful upload and confirming that **only the lab object** is targeted, run:

```bash
# DESTRUCTIVE: request deletion of the exact named lab object.
python cleanup_s3.py
```

Expect `Delete requested for s3://...`. This is a deletion request, not proof that all data is gone. Refresh the S3 Console and verify the current object is absent. In a versioned bucket, enable **Show versions** and inspect the lab key; an object deletion can leave a delete marker and stored versions. If authorised and no retained data is needed, remove only the versions and delete marker belonging to this exercise after checking them. Never delete other objects or shared buckets. Check billing after finishing. No bucket is created or deleted by these scripts.

## Files

- [`upload_to_s3.py`](upload_to_s3.py)
- [`cleanup_s3.py`](cleanup_s3.py)
- [`.env.example`](.env.example)
- [Additional examples](additional-excerpts.md)

[← Chapter 10](../chapter-10-ai/README.md) · [Return to the repository](../README.md)
