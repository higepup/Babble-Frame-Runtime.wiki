The build profile is set with `-DBABBLE_PROFILE=<profile>` when configuring CMake.

| Profile | Used by | What it builds |
|---|---|---|
| `dev` (default) | `babble build`, `tools/sync_to_frame.sh` | Everything, including unfinished features. |
| `release` | GitHub releases | The USB Babble tracker as the only mouth. |

The `release` profile leaves out the Frame's front-port mouth cameras and their camera arbiter, the visualizer
launcher, the camera-stream switch and the unused models. Every profile has all three outputs: VRCFaceTracking,
VRChat Native and Babble OSC, and the whole tuning suite.

`-DBABBLE_UPDATE_REPO=owner/name` sets the GitHub repository whose releases the runtime updates from. Release builds
from GitHub Actions set it to the repository they are built in (see [Releases](Releases)); dev builds don't update.
