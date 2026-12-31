# Chiaki Controller — adaptor controller mod

Controller-only adaptor + trigger mods (patch 02). App name
stays **Chiaki Controller**, repo stays
`Reckless420/chiaki-controller-only`.

Ashton's ask (2026-12-30): *"Chiaki app for just controller
connection only, non need for video on screen or buttons, and
that the touch pad works."* / *"So its just like an adaptor"*

DS4 → S25+ phone (Bluetooth or USB) → WiFi Remote Play → PS5.
He plays on the TV. The phone is only an adaptor: black status
screen, no video, no on-screen game buttons, DS4 touchpad
swipe + click forwarded to the game.

Separate app and separate repo from frame-gen
(`Reckless420/chiaki-ng`) and aim assist
(`Reckless420/chiaki-aim-assist`), so it doesn't mess with
either. Based on clean stock chiaki-ng 1.10.1. No aim assist,
no frame generation, no anti-recoil.

## Install / first use

- App name **Chiaki Controller**, applicationId
  `com.metallic.chiaki.controller` — installs alongside his
  other Chiaki builds without replacing them.
- **Pair/register the PS5 in this app once** (separate app =
  separate storage; registrations from the other Chiaki apps
  do not carry over). Or export settings from another Chiaki
  and import them here (Settings → Export/Import).
- Connect the DS4 to the phone first (Bluetooth pairing or
  USB), then tap the console. Black screen shows: connection
  state, controller name, touchpad swipe/click counters,
  build version, and a Disconnect button. Screenshot that
  screen if something doesn't work — it shows which stage
  failed.
- Keep the phone screen on while playing. Pointer capture
  (how the DS4 touchpad reaches the game instead of moving a
  phone cursor) needs a focused window, so screen-off is
  **not** promised. The screen is black and dim; that's the
  battery saving.

## How "controller-only" works (honest version)

Remote Play has no true controller-only mode: the PS5 still
negotiates and sends a stream. This app makes it as small
and as cheap as the protocol safely allows:

- **Forced profile** (not a setting, forced in Java
  `Preferences.videoProfile` and again in native
  `sessionCreate`): 640×360, 30 fps, 2000 kbps, H264 — the
  smallest profile libchiaki defines (360p preset bitrate in
  `lib/src/session.c`).
- **Audio+video disabled**: native sets
  `CHIAKI_AUDIO_VIDEO_DISABLED`, upstream libchiaki's own
  flag (the desktop GUI's "Audio and Video Disabled"
  setting). Takion drops video packets before parsing and
  audio packets (except haptics) after parsing, so nothing
  reaches a decoder. One upstream tweak: stock put
  `max_fps=0` in the launch spec when video was disabled;
  this build asks for a known 360p/30 profile instead
  (`lib/src/session.c`).
- **No decoders linked**: video-decoder, audio-decoder and
  Oboe audio-output are removed from the build. Discard
  sinks are registered instead (returning "processed" keeps
  libchiaki's reference-frame/corrupt-frame/packet-stats
  feedback working as stock; a NULL audio sink would leak
  jitter-buffer frames in `audioreceiver.c`).
- **No video surface, no touch controls**: the touch-controls
  package, SurfaceView and stream settings are removed, not
  just hidden. Settings left: registered hosts, swap
  Cross/Circle, phone rumble, verbose log, logs,
  export/import.
- **Phone motion sensors off**: stock polled the phone gyro
  at 250 Hz. The phone is an adaptor sitting still, so that
  is removed. Android doesn't expose the DS4 gyro as a
  gamepad axis, so gyro is not forwarded.
- Rumble: PS5 rumble events vibrate the **phone** (stock
  Android behaviour). DS4 rumble forwarding is not stock and
  is not included.

So the PS5 still encodes/sends a minimal 360p stream over
WiFi and the phone drops it — that network/PS5 cost cannot
be removed over Remote Play. What is removed is all phone
decode/render/audio work, the on-screen controls, and the
sensor polling.

## Touchpad

Ported from the aim-assist project's patches 07/18 (which
fixed the dead DS4 touchpad): pointer capture on the black
status screen + generic-motion fallback, exact source
matching (`SOURCE_MOUSE` / `SOURCE_MOUSE_RELATIVE` /
`SOURCE_TOUCHPAD`, never a class mask that would hijack the
touchscreen), relative movement accumulated into an absolute
1920×942 PS touchpad touch, primary-button press =
`BUTTON_TOUCHPAD` click, 150 ms stillness lift, no lift
while click-held, clear on pause/focus-loss/disconnect so
nothing sticks. Status screen counts swipes/clicks and the
session log records them (flushed line by line).

## Trigger mods (adaptor controller mod, patch 02)

Why: Ashton's DS4 triggers don't fully register most of the
time in GTA 6 — driving (gas/brake) and working out (hold
triggers in a zone, then slowly let go). Calibration is the
main fix; hair triggers are for shooters.

Each mod is its own toggle in Settings → **Adaptor
controller mod — triggers**, **all default OFF = completely
stock input**. No trigger swap, no profiles (both dropped in
planning). Settings are set before connecting; the black
status screen shows active mods plus live **raw % → output %**
for L2/R2, so a screenshot proves what the mod did.

- **Trigger calibration** — tap **Calibrate triggers** on
  the black status screen, squeeze L2 + R2 fully a few times
  in the 8-second window (triggers are suppressed while
  capturing, so it can't drive/shoot in game). Each
  trigger's real max is recorded and mapped to 100%, analog
  travel preserved. Captured max is shown on screen and in
  Settings; a max under 30% is rejected as a partial squeeze
  (old calibration kept). Re-calibrate any time with the
  button; Settings → Reset calibration forgets it.
- **Deadzone + curve** — inner deadzone 0–30%, curve Linear /
  Fast ramp / **Slow ramp** (default; finer mid-range for
  holding the workout zone).
- **Release smoothing** — strength 1–10 (default 5). Slow
  let-go glides down evenly instead of dropping in
  worn-trigger jumps; pressing is instant, full release and
  big fast drops snap immediately, so no added lag when the
  finger comes off.
- **Hair L2 / Hair R2** — separate toggles, threshold slider
  5–50% (default 10%, 3-point hysteresis). Slight press =
  full. For shooters; leave off for GTA driving/workout.
- **Rapid fire** — rate 5–20/sec (default 10), **only while
  aiming (L2 held)** and R2 held; hip-fire stays normal,
  stops instantly on either release. **Offline/story only,
  never online.**

Order of operations: calibration/saturation →
deadzone/curve → hair override (per side) → release
smoothing → rapid fire taps the final R2 output. No stuck
inputs on disconnect/pause; touchpad/buttons/sticks
untouched. Build identity: `1.10.1-controller2` on the
status screen.

## Build

GitHub Actions workflow `.github/workflows/android.yml`
("Build Android APK", manual + push on android/lib paths)
builds a debug APK artifact `chiaki-controller-android-debug`
with JDK 17, SDK 35, NDK 28.2.13676358, CMake 3.22.1,
minSdk 24 / targetSdk 35. Green = compiled only, **not**
phone-proven. Local checks: `scripts/verify.sh` in the
project folder (patch applies cleanly to pristine 1.10.1,
audits, touchpad mapping model).

## Test steps (S25+)

1. Install APK, open **Chiaki Controller**, register the PS5
   once (PS5: Settings → System → Remote Play → Link Device
   for the PIN).
2. DS4 connected to phone by Bluetooth. Tap the console.
   Black screen should go Connecting → "Connected —
   controller is live", controller name shown.
3. On the TV: buttons, sticks, triggers, D-pad, Options,
   Share, PS button.
4. Touchpad: swipe and click in a game/menu that uses the
   touchpad (e.g. map swipe / touchpad click). Phone screen
   counters should go up; no mouse cursor should appear.
5. Disconnect button on the phone ends the session cleanly;
   reconnect works. Pull the DS4 Bluetooth mid-press:
   nothing should stay stuck in the game.
6. If anything fails: screenshot the black status screen
   and send the session log (Settings → Logs).

### Trigger-mod test steps (controller2)

1. Settings → Adaptor controller mod: turn on **Trigger
   calibration** only. Connect, tap **Calibrate triggers**,
   squeeze L2+R2 fully a few times. Screen should show
   captured max % (e.g. L2 max 72%). Screenshot it.
2. GTA 6 driving: full gas and full brake should now reach
   full (raw % tops out at your captured max, output hits
   100%). Part-throttle should still feel smooth/analog.
3. Turn on **Deadzone + curve** (Slow ramp) and **Release
   smoothing** (5). Workout: hold in the zone, then slowly
   let go — output % should glide down evenly, no jumps,
   and snap to 0 when you fully let go.
4. Offline/story shooter only: Hair L2 + Hair R2 on —
   slight press = full. Rapid fire on — hold L2 + R2 taps
   automatically, hip-fire (no L2) stays single, releasing
   either stops it instantly.
5. Turn everything off: triggers back to exactly stock.
   Screenshot the status screen + session log if any stage
   misbehaves (raw vs output % shows which stage).

Unproven until that test: that the PS5 keeps the session up
with audio+video disabled from Android (desktop libchiaki
ships the same flag), touchpad feel, input latency, battery.

## Project folder layout (local)

- `fork-ready/` — standalone repo tree to upload as
  `Reckless420/chiaki-controller-only` (public, matching
  chiaki-aim-assist). Includes `.github/workflows/android.yml`.
- `patches/01-controller-only.patch` — controller-only diff
  from pristine chiaki-ng 1.10.1 (40 files, uploaded, run #1
  green). `patches/02-trigger-mods.patch` — trigger mods on
  top of patch 01 (built locally, upload on Ashton's yes).
  `scripts/make-patch02.py` regenerates patch 02,
  `scripts/verify.sh` checks fresh apply of 01+02 + audits
  incl. trigger input→output tables (no local Java/Android
  SDK, so no local APK — GitHub Actions is the compile
  proof, Ashton's S25+ is the feel proof).
- `chiaki-controller-only-upload.zip` — zip of `fork-ready/`
  contents for the browser upload route.
- `UPLOAD.md` — exact repo-creation/upload/build steps and
  current status.

Status: patch 01 uploaded to the separate public repo, run
#1 green (compiled only), base adaptor S25+ test pending.
Patch 02 (trigger mods, controller2) built locally and
audited; upload/build only on Ashton's yes. Nothing is
phone-proven until his S25+ test.
