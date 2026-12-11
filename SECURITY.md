# Security & Safety – TARTARUS

TARTARUS analyses files that may be hostile, so safety rules apply to everyone who contributes.

## Project safety rules

1. **Images only.** TARTARUS accepts PNG, JPEG, BMP, GIF, WEBP and TIFF, checked by their real bytes (magic bytes), not the file extension.
2. **Nothing uploaded is ever executed.** Files are only read and parsed.
3. **All external tools run through one safe runner** (`backend/app/utils/runner.py`): no `shell=True`, with timeouts, output limits and a fresh temporary folder per job.
4. **The worker has no internet access** and runs as a non-root user.
5. **Uploads and results are deleted after 24 hours.** No accounts or personal data are collected.

## Rules for contributors

- Test samples in `samples/` must be **your own original images** with harmless flags in the format `TARTARUS{...}`.
- **No real malware**, no copyrighted images, no real people's personal data.
- Security testing (for example the self-audit issue) is allowed **only against your own local copy** of TARTARUS. Never test against someone else's server.
- Never commit secrets (`.env`, API keys, passwords). If you do by mistake, tell the mentor immediately so the secret can be changed.

## Reporting a vulnerability

If you find a security problem in TARTARUS:

1. **Do not** open a public issue with exploit details.
2. Message the mentors privately on Discord, or use GitHub's **Security → Report a vulnerability** if it is enabled for this repo.
3. Include what you found, the steps to reproduce it, and how serious you think it is.

We will reply within 48 hours during OpenCode '26.
