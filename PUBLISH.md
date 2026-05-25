# Publishing `sentry-workbench` to PyPI

This document describes how to publish a release of `sentry-workbench` to
PyPI. The same flow works for the initial `0.0.0` name reservation and for
any future release.

## Prerequisites (one time setup)

### 1. Create the PyPI account and API token

If you already published `sentry-uav`, you already have a PyPI account and
likely an `~/.pypirc` file. Skip to step 2.

Otherwise, follow the instructions in `sentry-uav/PUBLISH.md`, sections
"Create the PyPI account" and "Create an API token".

### 2. Use a project scoped token

After the very first upload, generate a token at
https://pypi.org/manage/account/token/ with scope
**Project: sentry-workbench** and update `~/.pypirc` to use it. For the
very first upload, an "Entire account" token is required because the
project does not exist yet.

### 3. Install build tooling

```powershell
python -m pip install --user --upgrade build twine
```

## Release flow

Run every command from inside `C:\python-projects\drones\sentry-workbench\`.

### 1. Clean previous artifacts

```powershell
Remove-Item -Recurse -Force dist, build, src\sentry_workbench.egg-info -ErrorAction SilentlyContinue
```

### 2. Build the sdist and the wheel

```powershell
python -m build
```

Expected output: two files in `dist/`, named
`sentry_workbench-<VERSION>.tar.gz` and
`sentry_workbench-<VERSION>-py3-none-any.whl`.

### 3. Validate the metadata

```powershell
python -m twine check dist\*
```

Both files must report `PASSED`.

### 4. Optional, dry run against TestPyPI

```powershell
python -m twine upload --repository testpypi dist\*
```

### 5. Upload to real PyPI

```powershell
python -m twine upload dist\*
```

Twine prints the URL of the new release.

### 6. Verify the upload

```powershell
python -m pip install sentry-workbench==0.0.0
python -c "import sentry_workbench; print(sentry_workbench.__version__)"
```

Expected output: `0.0.0`.

## Troubleshooting

See `sentry-uav/PUBLISH.md`, section "Troubleshooting". The same errors and
solutions apply to `sentry-workbench`.

## Versioning policy

Same as `sentry-uav`:

- `0.0.x` is the name reservation series. Do not depend on it.
- `0.1.0` is the first functional release, tied to the system paper.
- `0.x.y` allows breaking changes between minor versions, documented in
  `CHANGELOG.md`.
- `1.0.0` freezes the public API and the Streamlit URL structure.
