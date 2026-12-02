Babble Frame Runtime reads the Steam Frame's eye cameras, and a wired Babble face tracker for the mouth, and runs a
set of optimized neural networks to output expression values (eye openness, widening, pupil dilation; jaw, lips,
cheeks and tongue), which it sends to VRChat, Resonite,
VRCFaceTracking or any OSC app.

It is installed as a SteamVR driver for settings integration. The driver starts the runtime as a separate process
and restarts it if it stops, so a problem in the runtime never affects SteamVR.

## Tracking

- **Eye expressions:** openness, widen and pupil dilation per eye.
- **Mouth tracking:** 43 blendshapes from a wired Babble face tracker plugged into the headset.
- **Gaze:** each eye's own gaze from the headset's eye service, or SteamVR's combined gaze.
- **Presence:** tracking pauses while the headset is off the head (proximity sensor), and the cameras turn off.
- **SteamVR Settings:** an Expression Tracking section to turn mouth and eye tracking on and off and set the eye
  tracking rate.
- **Outputs** (see [Installing](Installing#choosing-an-output)):
  - VRChat native face tracking, straight into VRChat with nothing on the PC.
  - Resonite, through its built-in Babble driver (Babble OSC).
  - Any other OSC app, through the tuning suite's OSC routes.
  - VRCFaceTracking, for VRChat avatars with custom VRCFT parameters.
  - Babble OSC in the Baballonia format, for other apps that read it.
  - A plugin interface for other outputs.
- **Dataset capture:** an optional guided recording app, installed from the Babble tab's Diagnostics page.

Work in progress. The mouth and eye models are prototypes; the runtime keeps models swappable so better ones can be
dropped in.

## Tuning suite (this fork)

Tools for tuning and debugging the tracking, used from a browser (a tuning web UI that the runtime serves) or in VR
(the Babble tab). The full guide is [Tuning Suite](Tuning-Suite).

- **Live view:** the eye and face camera previews, and every tracked value before and after remapping.
- **Remapping:** per-signal sliders (ranges, deadzones, curves, gain, smoothing, rate limits), combining signals,
  calibration, and profiles.
- **Eyes:** linking the two eyes (lid sync with winks, blink coupling, gaze vergence) and a guided per-eye
  calibration.
- **OSC:** routes that send face and eye to any host:port in the VRCFT v2, Baballonia, EyeTrackVR, Resonite or a
  custom layout, and a monitor that shows every OSC message sent and received.
- **Custom face models:** run your own `.onnx` or `.pte` model.
- **Personal face training:** prompted expressions, recorded and redone step by step, then a fast correction or a
  whole face model trained on the headset.
