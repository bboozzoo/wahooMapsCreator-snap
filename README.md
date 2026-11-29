# wahooMapsCreator snap packaging

Snap packaging for [wahooMapsCreator](https://github.com/treee111/wahooMapsCreator),
maintained separately from the upstream repository. The snap is built from
pinned upstream release tags with a small set of local patches (see
[patches/](patches/)), so this repository contains only packaging and no
fork of the upstream code.

The snap is strictly confined, based on `core26` (Ubuntu 26.04), and ships
everything wahooMapsCreator needs — a Python 3.14 virtualenv with GDAL,
shapely and the tkinter GUI stack, a JRE with Osmosis and the mapsforge
map-writer plugin, osmium, and xz/zip — so nothing else has to be installed
on the host.

## Status

The snap is `grade: stable` and the `wahoomc` name is registered in the Snap
Store, but nothing has been released yet. Build it locally or grab the
artifact from a [Build](.github/workflows/build.yml) workflow run.

## Build and install

```sh
snapcraft pack
sudo snap install --dangerous ./wahoomc_*.snap
```

## Usage

The upstream commands work unchanged:

```sh
wahoomc.wahoomc cli -co malta     # CLI
wahoomc.wahoomc gui               # tkinter GUI
wahoomc.wahoomc-gui               # same GUI via desktop entry
```

Maps are written to `~/wahooMapsCreatorData`, as with the other
installation methods, and survive snap refreshes. To write maps directly to
a mounted SD card or USB stick, connect the interface manually:

```sh
sudo snap connect wahoomc:removable-media
```

Contour lines (`--contour`) are not available in the snap, because
`phyghtmap` is not packaged for Ubuntu 26.04. All other options work.

## Keeping in sync with upstream

`snap/snapcraft.yaml` pins the upstream release via `source-tag`
(currently `v4.4.0`). [Renovate](renovate.json) (hosted GitHub App — enable
it for this repository under *Settings → Applications*) opens a PR bumping
the tag whenever upstream publishes a release; the PR CI rebuilds and
re-tests the snap, so merging it is all it takes to track a release.

The snap-specific fixes live in [patches/](patches/) and are applied during
the snapcraft pull step:

1. **Search system paths for the Osmosis mapwriter plugin** — honour
   `WAHOOMC_OSMOSIS_PLUGIN_DIR`, then `/usr/share/osmosis`, before the
   plugin directory in the user home, so the bundled plugin is used.
2. **Fail cleanly on a missing sub-command, skip setup for `--help`** —
   `--help` answers offline without creating user directories, a missing
   sub-command reports an argparse usage error instead of a traceback.
3. **Treat a null Geofabrik parent as no parent** — Geofabrik lists
   top-level maps with `"parent": null`, which upstream fed into a
   `sorted()` call and crashed on; `wahoomc cli` stopped right after
   downloading `geofabrik.json`.

If a patch no longer applies after a tag bump, regenerate it against the
new tag from the `bboozzoo/snap-package` branch of the fork (or drop it, if
it was merged upstream).

## CI

The [Build](.github/workflows/build.yml) workflow (adapted from
[pi-coding-agent-snap](https://github.com/canonical/pi-coding-agent-snap))
packs the snap with `snapcraft` and runs the spread smoke test
([tests/smoke/wahoomc](tests/smoke/wahoomc/task.yaml)) inside an
Ubuntu 26.04 VM via [image-garden](https://github.com/canonical/image-garden).
The built snap is attached to the run as an artifact.

Releasing is manual for now. CI does not publish; upload a build with
`snapcraft upload --release=edge wahoomc_*.snap`, and promote with
`snapcraft release wahoomc <revision> <channel>` once a build has been
smoke tested on a desktop.

## License

MIT, as upstream. See [LICENSE](LICENSE).
