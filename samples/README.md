# Sample Corpus

These are test images with hidden flags. Every analyzer in TARTARUS is tested against them (Issue #8).

## Folder layout

Each sample lives in its technique folder, and **every contributor uses their own files**. There is no shared answers file, so PRs never conflict.

```
samples/
  <technique>/
    <github_username>.<ext>     # the image (under 2 MB)
    <github_username>.json      # the answer
    <github_username>.md        # how you hid it (3-5 lines, your own words)
```

**Technique folder names:** `lsb`, `steghide`, `appended-zip`, `exif`, `png-chunk`, `bit-plane`

## Answer file format (`<github_username>.json`)

```json
{
  "technique": "steghide",
  "tool": "steghide",
  "password": "kaizen123",
  "flag": "TARTARUS{hidden_in_plain_sight}"
}
```

Use `"password": null` if no password is needed.

## Rules

- **Your own original image only**: your photo or your drawing. No copyrighted or downloaded images.
- **No real malware**, no faces, no personal information.
- Flag format: `TARTARUS{...}`
- Before you start, check that the technique doesn't already have 3 or more samples.
- The first line of your PR description must be: `Issue: #8`
