## This fork's release

On the Steam Frame, switch to Desktop Mode, open Konsole and paste:

```
curl -fsSL https://raw.githubusercontent.com/higepup/Babble-Frame-Runtime/feature/tuning-suite/tools/get.sh | BABBLE_REPO=https://github.com/higepup/Babble-Frame-Runtime bash
```

It downloads the newest release of this fork, checks it against the release's SHA-256 checksum, installs it in your
home folder and restarts SteamVR. It replaces any other Babble install, including an upstream one.

Options go after `bash -s --` (for example `... | BABBLE_REPO=https://github.com/higepup/Babble-Frame-Runtime bash -s -- --prerelease`):

| Option | Effect |
|---|---|
| `--version TAG` | install that release (for example `V1.4-Beta-1`) instead of the newest |
| `--prerelease` | take the newest release even if it is a pre-release |
| `--dir DIR` | where the driver folder goes |
| `--no-restart` | don't restart SteamVR; the new build loads on its next start |

To install by hand, download the `.tar.xz` from the [Releases page](https://github.com/higepup/Babble-Frame-Runtime/releases),
unpack it on the headset and run `./install.sh`.

## After installing

- Settings are in SteamVR Settings, under **Expression Tracking**.
- The **Babble** tab in the SteamVR dashboard is on after you install. To hide it, turn off **Show App Window**.
- **Updates** appear in the Babble tab next to the version. This fork's builds update only from this fork's
  releases, never from upstream.
- **Uninstall:** run `~/.local/share/babble-frame-runtime/uninstall.sh`.

## VRCFaceTracking module

Until further notice, this
[VRCFT module](https://raw.githubusercontent.com/Project-Babble/Babble-Frame-Runtime/refs/heads/main/VRCFaceTracking.Baballonia_v4.0.0.zip)
is required on the PC for VRCFaceTracking to receive the tracking.

## Upstream release

To go back to the upstream Babble Frame Runtime (without the tuning suite), run its installer on the headset:

```
curl -fsSL https://raw.githubusercontent.com/Project-Babble/Babble-Frame-Runtime/main/tools/get.sh | bash
```

## A dev build

To build from source and run that on the headset instead, see [Building](Building).
