# Contributing

## Bumping the vendored upstream (deliberate, human-reviewed)

This repository pins
[`microsoft/msbuild-extractor-sample`](https://github.com/microsoft/msbuild-extractor-sample)
to a **specific commit** via the git submodule at
`vendor/msbuild-extractor-sample`. We never track a branch, and CI never
merges a bump on its own — a human reviews upstream changes before we pull
them in.

Every other Monday the `upstream-bump` workflow
(`.github/workflows/upstream-bump.yml`) checks upstream for a newer `vX.Y.Z`
release tag. If it finds one, it performs steps 2–3 below, reports whether the
local patches still apply (step 4), and opens a pull request assigned to the
repo owner for review. It can also be run on demand from the Actions tab. The
manual steps below remain the way to adopt an untagged commit or to finish a
bump whose patches need rebasing.

Current pin: **`ac8ed80b4f6b944d3ca36e5847f370a6d53b69e5`** (tag `v0.3.0`).

To bump to a new upstream commit:

1. Review the upstream changes you intend to adopt (diff since the current pin):

   ```bash
   git -C vendor/msbuild-extractor-sample fetch origin
   git -C vendor/msbuild-extractor-sample log --oneline ac8ed80..origin/main
   ```

   Prefer a tagged release commit over an arbitrary `main` HEAD. Confirm the
   commit is stable (not mid-feature) before adopting it.

2. Move the submodule to the chosen commit (use the full SHA, not a branch):

   ```bash
   git -C vendor/msbuild-extractor-sample checkout <NEW_SHA>
   git add vendor/msbuild-extractor-sample
   ```

3. Update the pin references so they stay in sync with the submodule:
   - `CONTRIBUTING.md` (this file — the "Current pin" line above)
   - `NOTICE` (the "Vendored at commit" line)
   - `README.md` (the "Pinned upstream commit" section)

4. Check whether `packaging/python-wheel/patches/*.patch` still apply cleanly
   against the new commit (`build.ps1`/`build.sh` will fail loudly if not):

   ```bash
   for p in packaging/python-wheel/patches/*.patch; do
       git -C vendor/msbuild-extractor-sample apply --check "$p" || echo "NEEDS REBASE: $p"
   done
   ```

   If a patch no longer applies, rebase it against the new commit (or drop it
   if upstream already fixed the underlying issue) and update
   `packaging/python-wheel/patches/README.md` accordingly.

5. Commit with a message that records the old → new SHA and a one-line summary
   of why, then open a pull request for review:

   ```bash
   git commit -m "Bump msbuild-extractor-sample to <NEW_SHA> (<upstream tag/reason>)"
   ```

6. Cut a new release tag (`vX.Y.Z`) once merged — see below.

## Cutting a release

The wheel version is derived from the git tag, so releasing is just tagging:

```bash
git tag v0.2.0
git push origin v0.2.0
```

The `build-and-publish` workflow builds the `win_amd64` and
`manylinux_2_35_x86_64` wheels from the tag and publishes both to PyPI (see
the "Publishing" section of the README for the one-time PyPI
trusted-publisher setup). Do not hand-edit a version string — `setup.py`
reads `MSBUILD_EXTRACTOR_VERSION`, which CI sets from the tag.

## Changing workflows (actions lockfile)

Every action the workflows use is pinned to a commit in
`.github/workflows/actions.lock`, and GitHub runs exactly those commits. The
file is machine-generated: never edit it by hand. After adding, removing or
changing a `uses:` line, or adding a workflow, regenerate it and commit it
together with the workflow change:

```bash
gh extension install github/gh-actions-lock   # once
gh actions-lock                                # update the lockfile
gh actions-lock --verify                       # what CI checks
```

The `verify-lockfile` workflow fails pull requests whose lockfile is stale.
Dependabot (`.github/dependabot.yml`) bumps actions weekly and updates the
lockfile in the same pull request. Review lockfile diffs like code: a changed
`commit:` is a change to what runs in CI.

## Building the wheel locally

Requires the .NET 10 SDK. To *run* the built tool, also requires Visual
Studio Build Tools with the C++ workload (Windows) or a toolchain from
`tools/setup-linux-toolchain.sh` (Linux) — see the README.

```powershell
# Windows
git submodule update --init --recursive
pwsh packaging/python-wheel/build.ps1
python -m build --wheel packaging/python-wheel
```

```console
# Linux
git submodule update --init --recursive
packaging/python-wheel/build.sh
python -m build --wheel packaging/python-wheel
```
