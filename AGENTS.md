# AGENTS.md

Snap packaging for upstream [wahooMapsCreator](https://github.com/treee111/wahooMapsCreator).
Packaging only — the upstream source is **not** vendored or forked here.

## Layout

| Path | What it is |
|---|---|
| `snap/snapcraft.yaml` | The snap. Fetches upstream git at `source-tag: v4.4.0`, applies `patches/` in `override-pull`. |
| `snap/command-chain/osmosis-home.sh` | Pre-launch wrapper; creates a writable Osmosis plugins dir under `$SNAP_USER_COMMON`. |
| `snap/gui/` | Desktop entry + icon for the GUI app. |
| `patches/` | Snap-only source fixes, numbered for apply order. |
| `tests/smoke/wahoomc/task.yaml` | Spread smoke test. |
| `spread.yaml`, `.image-garden.mk` | Spread config; ubuntu-cloud-26.04 VM via image-garden. |
| `.github/workflows/` | `build.yml` is the entry point; the rest are `workflow_call` reusables. |
| `renovate.json` | Bumps `source-tag` when upstream releases. |

## Invariants

- **Patches must apply cleanly to the pinned tag.** `override-pull` runs plain `git apply`, so a tag bump that breaks a patch fails the build rather than silently dropping a fix. Verify before bumping:
  ```sh
  git -C <upstream-checkout> worktree add --detach /tmp/t v4.4.0
  git -C /tmp/t apply --check $PWD/patches/*.patch
  ```
- **Keep patches as patches.** They are snap-specific (plugin lookup paths, `--help` before setup); do not fork upstream code into this repo. If upstream merges one, delete it from `patches/`.
- **`source-tag` version == `setup.cfg` version.** `override-build` derives the snap version from `setup.cfg`, which upstream keeps in sync with the release tag.
- **amd64 only.** core26 stage-packages (`openjdk-26-jre-headless`, `python3.14-tk`) have no other architecture story; CI has no arm64 jobs. Do not add them without checking those packages exist.
- **No store publishing yet.** `grade: devel`, the `wahoomc` name is unregistered. `snapcraft-upload.yml`/`snapcraft-promote.yml` were deliberately left out; CI stops at build + spread and attaches the `.snap` as an artifact.

## Workflow files

`build.yml` (triggers, paths filter) → `tasteful-crafts.yml` (job graph: discover spread systems, pack, spread) → `snapcraft-pack.yml` and `spread.yml` (the actual work) + `install-cached-snap` action. `tasteful-crafts.yml` is the file to edit for job-graph changes; the two leaf workflows are mostly upstream-verbatim from [pi-coding-agent-snap](https://github.com/canonical/pi-coding-agent-snap) and are easiest kept that way.

## Local verification

```sh
snapcraft pack                          # ~10 min, produces wahoomc_<ver>_amd64.snap (~195 MB)
snap install --dangerous ./wahoomc_*.snap
snap run wahoomc.wahoomc --help         # must be instant and offline
spread -list                            # garden:ubuntu-cloud-26.04:tests/smoke/wahoomc
```

Getting a spread run to actually boot a VM is flaky on some hosts (qemu under the confined `image-garden` snap cannot write `/var/tmp`, and the unconfined `image-garden` may not create its pidfile under `/run/user/$UID`). When that happens the failure is environmental — check `*.stderr.log` — and `snapcraft pack` plus a manual `snap install` is the fallback verification.

## Conventions

- Commits signed off (`git commit --signoff`), terse imperative subject, body only when it carries the why.
- `.gitignore` covers snap build output and image-garden VM artefacts (`*.qcow2*`, `*.serial.log`, `*.run`, …); generated files must not be committed.
