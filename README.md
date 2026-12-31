# Chiaki Controller — adaptor controller mod

Controller-only adaptor + trigger mods (patch 02) +
stream dropdown (patch 03) + aim assist/anti-recoil
(patch 04) + launch-crash fixes (patches 05-07) + simple
two-tier settings (patch 08, controller8). App name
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
either. Based on clean stock chiaki-ng 1.10.1. No frame
generation; aim assist/anti-recoil are patch 04 toggles,
default off (below).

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
controller mod — basic** (patch 08; fine-tuning sliders
under **Show advanced settings**), **all default OFF = completely
stock input**. No trigger swap, no profiles (both dropped in
planning). Sliders/values are set in Settings; since patch
03 the black status screen also has a **Trigger mods ▾**
dropdown with the six on/off toggles only (same names, same
saved settings as the Settings tab), applying live
mid-session without disconnecting — e.g. COD with hair
triggers/rapid fire on, then switch to GTA and flip hair/
rapid OFF and calibration/smoothing ON for driving and the
workout zone-hold, all without leaving the stream screen.
The panel stays open while flipping several toggles; tap
outside it, **Close**, or Back to dismiss. The black status
screen shows active mods plus live **raw % → output %**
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
- **Rapid fire** — rate 5–20/sec (default 10, Ashton's
  sweet spot), **only while aiming (L2 held)** and R2 held;
  hip-fire stays normal, stops instantly on either release.
  **Aim + Share switches rapid fire** (Basic toggle, default
  ON, patch 08): while aiming, tap Share to arm/disarm
  rapid fire per gun — Share is blocked while aiming so
  the PS menu won't open, Share still works normally when
  not aiming, Cross/jump is untouched, phone buzzes (two short
  = ARMED, one long = DISARMED) and the status line shows
  ARMED/DISARMED. Starts DISARMED every connect and on
  disconnect/pause, so other guns stay normal; turn the
  toggle off for the old always-on-while-aiming behaviour.
  **Offline/story only, never online.**

Order of operations: calibration/saturation →
deadzone/curve → hair override (per side) → release
smoothing → rapid fire taps the final R2 output. No stuck
inputs on disconnect/pause; touchpad/buttons/sticks
untouched. Build identity: `1.10.1-controller4` on the
status screen (patch 04 aim/recoil).


## Aim assist + anti-recoil (patch 04, offline/story only)

Ashton: *"Just aim assist and recoil i think matters most"*
from the ScottishTryHard v4.0 Zen script he supplied.
**Aim assist + anti-recoil behaviour adapted from
ScottishTryHard v4.0 by Taylordrift21 (free script)**,
reimplemented in our own Kotlin — no GPC code copied.
Fire/misc mods, profiles, OLED menu, layouts/remaps,
handgun/drive mode and quick toggles from that script are
NOT included. Rotational aim assist here is stick
micro-movement that keeps the game's own rotational assist
engaged; it is not AI/target detection (video is dropped).
**Offline/story only, never online** — same rule as rapid
fire. Each mod its own toggle in Settings → **Adaptor
controller mod — basic** (patch 08), all default
OFF = stock sticks; on/off switches also in the stream
screen **Controller mods ▾** dropdown (6 trigger switches; patch 08 removed the aim/recoil ones,
panel scrolls; sliders stay in Settings), applying live.

- **Standard anti-recoil** — vertical/horizontal strength
  -99..99, activation ADS+Fire / Fire only / both, mode
  Legacy (fixed) or Rumble (vertical += rumble/2 while
  rumble 11-89; PS5 rumble events do reach the app, fed to
  the engine even if phone vibration is off).
- **Advanced step anti-recoil** — V/H start/mid/end over
  three equal phases (time slider in 0.1 s, default 10 =
  1.0 s total, End then holds), modes Standard / Rumble /
  Hybrid (rumble on start phase only).
- **Recoil on the fly** — while aiming, D-pad Up/Down
  adjusts standard AR vertical by 2 and saves it (script
  step; script used configurable buttons, we use D-pad).
- **Taylor Assist** — versions V4/V5/V5+Boost/V6/V6++
  (polar-offset vs direct phases at 1000/1200 ms of fire),
  type Polar/Linear/Mixed, 13 shapes (Circular, Tall/Wide
  Oval, Spiral Oval, Spiral, Helix, KITT, Vertical Flare,
  Tartan Army, Jupiter, Bishop, Blade, Oscilirate),
  shape-direction, ADS speed, speed, radius, boost on fire
  (+ invert, strength, speed; rumble-fed), tracking
  (+ size, speed), activation ADS or Fire / ADS+Fire /
  Fire only / both. Angle advances at ADS speed while the
  stick is near centre (<10%), else Speed, as in the script.
- **Batts Assist** — sticky square: +RY, +RX+LX, -RY,
  -RX-LX steps of sticky time, size slider, same activation
  choices.
- **Strafe Assist** — left-stick wiggle alternating every
  20 ms for the first active-time ms of firing (script
  combo cadence with Taylor's internal angle at 0).
- **Headshot Assist** — upward right-stick offset for the
  first hold-time ms of firing.
- **Auto Aim** — in the script this is simply: firing
  forces ADS on (and satisfies AR/AA activation gates).
  Implemented exactly that way.

Stick order: physical stick → Taylor/Batts micro-movement
→ strafe → headshot → anti-recoil → clamp. AR/Batts/
strafe/headshot use the script's headroom-scaled offset
(`out = cur + value*(100-|cur|)/100`), so a hard user push
is fought less and never overridden; Taylor adds its curve
point directly, clamped. Script scale -100..100 on a 10 ms
loop converts to Chiaki Short sticks (×327.67) with angle
advance scaled by dt/10. Ashton feels no input delay
through the adaptor chain, so defaults are the script's
as-is, not pre-dampened.

Defaults (script source): AR strengths 0 (script ships 0,
set per gun — start V 15-25), activation ADS+Fire, Legacy;
step strengths 0, times 10 (script reads 0, unusable);
Taylor from the script Default preset row — Circular,
ADS speed 8, speed 15, radius 15, boost strength/speed 5,
tracking size/speed 2 — with type Polar and version V5
(script Default row type/version are disabled); Batts size
10, time 20; strafe active 300 ms, strength 50; headshot
strength 20, hold 800 ms. AA activation default ADS or
Fire (script fire-type 0).

### Aim/recoil test steps (controller4, offline/story)

1. Dropdown: flip **Taylor Assist** on mid-session, ADS in
   an offline shooter — crosshair should trace a tiny
   circle; radius slider up = bigger circle, down = subtler.
   Too shaky: radius 15 → 8-10, ADS speed 8 → 5. No feel:
   radius up, check activation is ADS or Fire.
2. **Standard anti-recoil** on, vertical 20, ADS+Fire:
   full-auto into a wall offline — climb should reduce.
   Still climbing: +5 steps (or Recoil on the fly: aim +
   D-pad Up). Pulling down: -5. Horizontal only if it
   consistently drifts one way.
3. **Step AR** instead of standard for guns whose recoil
   kicks then settles: e.g. V start 25, mid 18, end 14,
   time 10. Rumble mode if fixed strength feels uneven
   shot to shot.
4. **Batts** alone vs Taylor alone vs both — sticky feel
   differs; size 10/time 20 start, smaller size if it
   fights your aim.
5. Strafe/headshot: short early-fire effects only; if
   headshot overshoots, strength 20 → 10.
6. Auto Aim: hip-fire should snap ADS on. All toggles off
   = stock sticks exactly. Screenshot status (active mods
   line) + session log if anything sticks or fights.

## Simple settings (patch 08, controller8)

Ashton: *"Can you make the settings more simple"* then
*"Yeah i dont like the zen stuff, only my mods"* /
*"Keep Zen hidden in Advanced only"*. Settings is now
two tiers:

- **Adaptor controller mod — basic** (top, always
  visible): ONLY his trigger mods — calibration + reset,
  deadzone + curve, release smoothing, hair L2/R2, rapid
  fire + rate slider + Aim + Share switch — plain language,
  plus the
  **Show advanced settings** switch at the bottom. The
  stream dropdown is back to the same 6 trigger switches
  (aim/recoil switches removed from it).
- **Show advanced settings** (default OFF): reveals
  **Adaptor controller mod — advanced** with trigger
  fine-tuning (deadzone %, curve, smoothing strength,
  hair threshold) and ALL aim/recoil (Zen) mods —
  standard/step anti-recoil, recoil on the fly, Taylor,
  Batts, strafe, headshot, auto aim, every slider/picker.
  Credit + offline/story-only warning sit at the top of
  Advanced. Flipping the switch shows/hides live.

**Safety gate:** while Show advanced is OFF, aim/recoil
mods are disabled completely at runtime — the engine
gets all-off settings whatever toggles were stored
earlier (e.g. recoil on the fly left on in controller7),
so nothing Zen can silently stay active in normal use.
Turning Advanced back on restores the stored states.
Zen toggles changed in Advanced apply live on the next
dropdown flip / engine reload, and always on reconnect.

Nothing was removed and no setting changed key: each
preference exists exactly once, values stay saved while
Advanced is hidden, existing installs keep every
setting.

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

### Trigger-mod test steps (controller3)

0. Dropdown live-flip (the COD → GTA case): connect, tap
   **Trigger mods ▾** on the black screen, turn **Hair
   trigger L2/R2 + Rapid fire** ON (COD setup), close the
   panel (tap outside / Close / Back), confirm the status
   line lists them and touchpad swipe/click still works
   with no phone cursor. Reopen the dropdown, flip hair/
   rapid OFF and **Trigger calibration + Release
   smoothing** ON (GTA setup) — panel stays open while
   flipping, changes apply immediately with no disconnect,
   and Settings later shows the same on/off states.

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

Status: patches 01+02 uploaded, runs green (compiled only).
Patches 03+04 uploaded 2026-12-31, run #5 green, but the
controller4 build crashed instantly on icon tap on Ashton's
S25+ (nothing opened; earlier builds were never phone-tested,
so the launch bug may predate 03/04 — the dropdown panel is
stream-screen only and is not inflated at launch).
Patch 05 (controller5) built locally: stock native linking
restored (mediandk+oboe, decoder code still removed),
native/discovery/launch failures caught and shown on screen
instead of closing the app, bare-% strings fixed. Upload on
Ashton's yes; GitHub build = compile proof, his S25+ tap =
launch proof. If it still fails, the main screen now shows
"Launch error (screenshot this): ..." — send that screenshot.
Install: uninstall the crashing controller4 first if install
over it fails (debug signing differs per CI run); no data
clear needed otherwise, settings/registration are kept on
install-over.

Patch 06 (controller6) built locally 2026-12-31: controller5
still black-flashed and closed on icon tap after uninstall +
fresh install (stale install ruled out), and the patch 05
"Launch error" screen never showed. Launch-path diff vs the
working aim-assist build and pristine stock is minimal
(app id/version, FileProvider authority, strings, decoder
removal; manifest/theme/layout/gradle otherwise stock), so
the failure is before/outside the patch 05 catch, async
after onCreate, or native. Patch 06: ControllerApplication
uncaught-exception capture to last_crash.txt + next-launch
safe mode showing the trace (tap to clear + retry); whole
MainActivity.onCreate guarded incl. inflation; discovery
default OFF so launch touches no native code (turn Discovery
on from the main menu once open; manual console/register
work without it); explicit abiFilters arm64 first;
extractNativeLibs=true; CI inspects the built APK and fails
if lib/arm64-v8a/libchiaki-jni.so, libc++_shared.so or dex
are missing, printing badging + signing cert. Test: uninstall
old build first (debug signing differs per CI run), fresh
install controller6, tap icon. Opens = turn Discovery on in
menu and note if that crashes. Black flash then closes =
tap icon again: safe mode should show the saved crash trace,
screenshot it. Upload on Ashton's yes.

Patch 07 (controller7) built locally 2026-12-31: ROOT CAUSE
FOUND. Controller6's patch 06 error screen showed it on
Ashton's S25+: InflateException inflating activity_main
line 60, "Could not inflate Behavior subclass
com.metallic.chiaki.controller.main.
FloatingActionButtonBackgroundBehavior". Stock
activity_main.xml used relative layout_behavior names
(".main.FloatingActionButtonBackgroundBehavior" and
".main.FloatingActionButtonSpeedDialBehavior").
CoordinatorLayout resolves a leading-dot behavior name
against the runtime package (applicationId), not the code
namespace. Patch 01 changed applicationId to
com.metallic.chiaki.controller (install alongside the other
Chiaki builds; namespace stayed com.metallic.chiaki), which
silently repointed both behaviors at a package containing
no classes. That is the black-flash-and-close on every
build controller1-6. Manifest android:name=".main.
MainActivity" was never broken: AGP resolves manifest
names against the namespace. Fix: both layout_behavior
values now use full names com.metallic.chiaki.main.
FloatingActionButton*Behavior; no package renames. Audit
of every XML class reference (custom view tags,
layout_behavior, app:fragment, manifest components,
tools:context, menus/preferences) found exactly these 2
broken references; preferences.xml fragments already use
full names, and the only other
com.metallic.chiaki.controller strings in the tree are the
legitimate applicationId and FileProvider authority.
scripts/check-controller-only.py now audits every XML
class reference under both resolution rules (runtime
applicationId vs manifest namespace) and fails on any
relative layout_behavior, so this cannot regress (912/912
audits; reverting the two names makes it fail naming the
exact missing class from the screenshot). Patch 06
protections kept: discovery still default OFF for the
first-open test (turn Discovery on in the main menu once
it opens; manual console/register work without it), crash
capture + safe mode, CI APK inspection. Test: uninstall
old build first (debug signing differs per CI run), fresh
install controller7, tap icon: main screen should open.
Then Discovery on in menu, register/connect PS5, DS4 +
touchpad + trigger/aim toggles. Upload on Ashton's yes;
GitHub build = compile proof, his S25+ tap = launch proof.
