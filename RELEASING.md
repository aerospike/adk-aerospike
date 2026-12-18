# Releasing adk-aerospike

Releases go through Aerospike's JFrog flow, automated by [`.github/workflows/release.yml`](.github/workflows/release.yml) and the shared workflows in `aerospike/shared-workflows`. The workflow never uploads to PyPI directly: it builds, signs, and deploys to JFrog, and a maintainer promotes the release bundle to PROD in JFrog.

## What the workflow does

| Trigger | Mode | Result |
| --- | --- | --- |
| Push of a signed tag `vX.Y.Z` | release | Runs unit and integration tests, checks the tag against `pyproject.toml` and `__version__`, builds the sdist and wheel, checks the metadata (`scripts/validate_pypi_metadata.py`), GPG-signs and deploys them to JFrog, creates the `adk-aerospike` release bundle, and promotes it to **DEV** and **TEST**. |
| Manual run (**Actions → Release → Run workflow**) on any branch | dev | Same build, deployed to JFrog as `<version>.dev<run number>`. No release bundle. Tick **dry-run** to build and sign without uploading. |
| Pull request touching `release.yml` or `pyproject.toml` | check | Same as a dev build, always a dry run. |

## Cut a release

1. Open a version-bump PR that:
   - sets the new version in **both** `pyproject.toml` and `src/adk_aerospike/__init__.py`;
   - adds the release section to `CHANGELOG.md`.
2. Get it reviewed and merge it to `main`.
3. Tag the merged `main` HEAD with a **signed** tag and push it:

   ```bash
   git checkout main && git pull
   git tag -s v0.1.1 -m "v0.1.1"
   git push origin v0.1.1
   ```

   The tag minus its leading `v` must equal the version in `pyproject.toml` and `__version__`, or the workflow fails before building anything.

4. Watch the **Release** run in GitHub Actions. When it finishes, the `adk-aerospike` bundle for the new version is in JFrog at **TEST**.
5. A maintainer with JFrog access promotes the bundle to **PROD** in JFrog. That publishes the release to PyPI.
6. Confirm https://pypi.org/project/adk-aerospike/ shows the new version, then smoke test from a clean venv:

   ```bash
   pip install "adk-aerospike==0.1.1"
   python -c "import adk_aerospike; print(adk_aerospike.__version__)"
   ```

## Local build check (no upload)

```bash
python -m pip install build
python -m build
python scripts/validate_pypi_metadata.py
pip install dist/adk_aerospike-*.whl
```

Benchmark harness deps are **not** in the PyPI package — install with `pip install -r benchmarks/requirements.txt`.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Version job fails on a tag | Tag `v0.1.1` but `pyproject.toml` or `__version__` still has the old version |
| Version job fails on a manual run | `pyproject.toml` version already has a `.dev` segment |
| Build fails at the metadata check | Wheel still embeds VCS deps — remove optional extras with git URLs from `pyproject.toml` |
| Upload rejected as already existing | Version not bumped; released versions are immutable |
| Tag pushed on the wrong commit | Delete the tag (`git push origin :refs/tags/vX.Y.Z`), re-tag the merged `main` HEAD, push again. Only do this before the bundle is promoted to PROD. |
