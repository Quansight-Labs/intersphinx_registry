# Releasing

Releases are published to PyPI as `intersphinx_registry`, either by the "Release"
workflow or by pushing a git tag. Versions are calendar-based: `0.YYMM.D` (for example `0.2608.26` for
2026-08-26). The version lives only in `intersphinx_registry/__init__.py`
(`version_info`); flit reads it from there.

## Recommended: the "Release" workflow

In GitHub, open Actions, select "Release", and click "Run workflow" on `main`. The workflow:

1. computes the next version with `scripts/bump_version.py`
2. commits `release X` and creates the annotated tag `X`
3. builds the sdist and wheel
4. pushes the commit and tag to `main` using `GITHUB_TOKEN`
5. uploads the build to PyPI through trusted publishing in the `pypi` environment

Tick "Dry run" to do steps 1–3 without pushing or publishing.

The upload is a job in `release.yml` itself, not a call to `publish.yml`.
PyPI Trusted Publishing does not support reusable workflows, so PyPI must list
**`release.yml`** (environment `pypi`) as a trusted publisher, next to
`publish.yml`. A tag pushed with `GITHUB_TOKEN` also does not trigger
`publish.yml`, so the upload happens once.

The workflow builds whatever is on `origin/main`. Push your local commits first.

## Manual release

Use this if the workflow is unavailable.

```bash
git checkout main
git pull --ff-only origin main
python scripts/bump_version.py          # commits "release X", tags X (annotated)
git push origin main "$(git describe --tags --abbrev=0)"
```

Pushing the tag triggers `.github/workflows/publish.yml` ("Publish tag to PyPI"), which builds
and uploads to PyPI. To re-publish an existing tag, run "Publish tag to PyPI" by hand and enter the tag as `ref`.

Versions are `0.YYMM.D`. If today's version already exists, the script uses
tomorrow's date, so a second release on the same day still works.

## After releasing

1. Check that the run succeeded in GitHub Actions.
2. Check the new version on https://pypi.org/project/intersphinx_registry/.
3. Smoke test: `pip install -U intersphinx_registry && intersphinx-registry --version`.

To undo a bad tag before it is published, delete it locally and on the remote
(`git tag -d X && git push origin :refs/tags/X`), then revert the release
commit. If it was already published to PyPI, it cannot be re-uploaded under the
same version; release a new one instead.
