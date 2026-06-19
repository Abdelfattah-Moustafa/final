# Avatar demo — Ready Player Me + Kalidokit

A standalone preview of the avatar pipeline that will eventually replace the
stick figure in Together's sign-to-bridge product. Webcam → MediaPipe Holistic
→ Kalidokit rig values → Ready Player Me humanoid bones, all in the browser.

## Run it

It's a single static HTML file with no build step. From the repo root:

```bash
python -m http.server 5500
# then open http://localhost:5500/demo/avatar_demo.html
```

Allow webcam access. The default avatar URL in the panel is a public Ready
Player Me sample — paste any RPM `.glb` URL to swap.

## How it works

1. **Three.js** renders the scene and loads the RPM `.glb` via `GLTFLoader`.
2. **MediaPipe Holistic** (UMD bundle from the jsDelivr CDN) tracks pose, face,
   and both hands at ~30 fps.
3. **Kalidokit** (`Pose.solve`, `Face.solve`, `Hand.solve`) converts landmarks
   into VRM-style bone rotations.
4. A `BONE_MAP` in the file translates Kalidokit's VRM names
   (`LeftUpperArm`, `LeftIndexProximal`, …) to RPM's mixamo-style names
   (`LeftArm`, `LeftHandIndex1`, …) and applies them via a damped lerp so the
   motion isn't jittery.

## Porting into the real app

When you wire this into `app/templates/index.html` (and `index_ar.html`):

- Drop the `<script>` block into the existing dashboard, gated on the
  text-to-sign / speech-to-sign panel that currently renders the stick figure.
- The dashboards already use MediaPipe Holistic for sign → text, so you can
  share a single `Holistic` instance (just register a second `onResults`).
- For the **text → sign** path, you don't need the webcam: feed the cached
  landmark sequences from `/api/signs/batch` straight into `K.Pose.solve` /
  `K.Hand.solve` per frame (they accept the same landmark shape MediaPipe
  produces). The bone-driving code stays identical.
- Keep the avatar URL in a user setting so signers can pick their own RPM
  character.

## Caveats

- The default RPM URL is a public sample; if it disappears, generate your own
  free avatar at <https://readyplayer.me> and paste the `.glb` URL.
- RPM avatars are static (no jaw/eye blendshapes by default). If you need
  facial non-manual markers (eyebrow raise, mouth shape) for grammatical ASL,
  request the avatar with morph targets enabled or switch the rig to a VRM
  model — Kalidokit's `Face.solve` output already has the blendshape values
  ready.
