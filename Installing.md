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

## Choosing an output

The tracking can go to more than one place at once.

| Output | For | Turn it on | On the PC |
|---|---|---|---|
| **VRChat Native** | VRChat's own face tracking | Babble tab → Outputs | nothing |
| **Babble OSC** (port 8888) | Resonite's built-in Babble driver (eyes and face), and other apps that read the Baballonia OSC format | Babble tab → Outputs | allow UDP 8888 in Windows Firewall |
| **VRCFaceTracking** (on by default) | VRChat avatars with custom VRCFT face tracking parameters | Babble tab → Outputs | VRCFaceTracking with the Babble module |

**Resonite.** Turn on **Babble OSC** and leave **Send To** on Auto, which sends to the PC you stream from (or set
the PC address on the Outputs page). Then add `-ForceBabble` to Resonite's launch options in Steam. If the
Babble driver loaded, Resonite has a **Settings → Devices → Project Babble** section, where its port must match
(8888). The optional ResoniteBaballoniaEyeExpressions mod (2.1.0 or later) adds more Babble features. See
Resonite's [face and eye tracking setup](https://wiki.resonite.com/Face_and_Eye_Tracking_(Setup)).

The web UI's OSC page also has routes for VRChat avatar parameters (VRCFT v2 names), EyeTrackVR, plain
`/babble/face/…` and `/babble/eye/…` values for in-world OSC receivers or other apps, and any custom layout; see
[Tuning Suite](Tuning-Suite#osc).

**VRCFaceTracking module.** You need VRCFaceTracking only for VRChat avatars with custom VRCFT parameters. Until
further notice, it needs this
[Baballonia module](https://raw.githubusercontent.com/Project-Babble/Babble-Frame-Runtime/refs/heads/main/VRCFaceTracking.Baballonia_v4.0.0.zip)
on the PC to receive the tracking.

## Upstream release

To go back to the upstream Babble Frame Runtime (without the tuning suite), run its installer on the headset:

```
curl -fsSL https://raw.githubusercontent.com/Project-Babble/Babble-Frame-Runtime/main/tools/get.sh | bash
```

## A dev build

To build from source and run that on the headset instead, see [Building](Building).
