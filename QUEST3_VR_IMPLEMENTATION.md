# Quest 3 VR implementation status

This branch adds conventional Gamepad API input as groundwork. It does **not** add immersive WebXR rendering, head tracking, tracked-hand aiming, or stereoscopic output.

## What the current client does

- `client/map/MapScreen.vue` creates one HTML canvas for the game.
- `client/game/session.ts` sizes that canvas once and passes it to the engine.
- `client/game/engine.ts` sends keyboard, character, mouse, pointer-lock, and cursor events to the WASM engine through `_KB_Input`. It has no exported eye-pose, XR-frame, or per-eye render API.
- The generated engine glue transfers the canvas to an `OffscreenCanvas` on an engine worker. Its WebGPU path configures a single canvas context and presents a single game view.
- The repository README states that the original web renderer layer (`websys`, `webd3d`, and `websound`) is not published.

## Why JavaScript-only changes cannot complete full VR

A real first-person VR implementation needs two eye views for every XR frame, using the headset's predicted eye poses and projection matrices. It also needs a render target compatible with the active XR session. The current WASM boundary exposes no way to pass those poses or render separate eye views, and the renderer implementation needed to add those hooks is not present in this repository.
The public native KisakBlack dependency has an older stereo hook, but it is coupled to NVIDIA's NVAPI stereo handle and driver state (`NvAPI_Stereo_CreateHandleFromIUnknown`, `NvAPI_Stereo_IsActivated`, and `R_StereoActivated`). That is not a WebXR session or a Quest-compatible eye-rendering path, so it cannot be switched on for Quest by setting a browser option.

WebXR controller gamepads are attached to `XRInputSource` objects within an active `XRSession`; they are not generally returned by `navigator.getGamepads()`. The standard Gamepad API support in this branch is therefore a conventional controller fallback, not tracked Touch-controller support.

## Required work to finish

1. Obtain the source and build pipeline for the web renderer, or replace it with a renderer that can target WebXR.
2. Add a main-thread WebXR session manager and a graphics bridge to the engine worker.
3. Expose headset pose, per-eye view/projection matrices, and XR frame timing to the native renderer.
4. Render both eyes into the XR projection layer (or equivalent WebGPU XR layer) rather than mirroring one mono canvas.
5. Read `XRSession.inputSources` every frame and send controller poses, handedness, trigger/grip states, and thumbsticks to the game.
6. Verify on a physical Quest 3 in Meta Quest Browser, including frame pacing, controller aiming, menus, recentering, and safe session exit.

Until steps 1–5 are implemented, the feature must not be described as full VR.
