# Chiaki Controller — controller-only adaptor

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

Unproven until that test: that the PS5 keeps the session up
with audio+video disabled from Android (desktop libchiaki
ships the same flag), touchpad feel, input latency, battery.

## Project folder layout (local)

- `fork-ready/` — standalone repo tree to upload as
  `Reckless420/chiaki-controller-only` (public, matching
  chiaki-aim-assist). Includes `.github/workflows/android.yml`.
- `patches/01-controller-only.patch` — full diff from pristine
  chiaki-ng 1.10.1 (40 files); `scripts/make-patch.py`
  regenerates it, `scripts/verify.sh` checks fresh apply +
  audits (204/204 at last run; no local Java/Android SDK, so
  no local APK — GitHub Actions is the compile proof).
- `chiaki-controller-only-upload.zip` — zip of `fork-ready/`
  contents for the browser upload route.
- `UPLOAD.md` — exact repo-creation/upload/build steps and
  current status.

Status at last local check: built locally and audited;
repo creation/upload/build pending the browser route (see
UPLOAD.md). Nothing here is phone-proven until Ashton's
S25+ test.
