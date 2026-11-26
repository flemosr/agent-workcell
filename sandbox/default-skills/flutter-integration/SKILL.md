---
name: flutter-integration
description: Use for Flutter and Dart development in Agent Workcell, including local SDK checks and native/device workflows through flutterctl.
---

# Flutter Integration

## Local Flutter and Dart

Use the container SDK from the directory containing `pubspec.yaml` for `flutter pub get`,
`flutter analyze`, `flutter test`, and `dart format`. Run the checks relevant to your changes.
The container wrappers and host bridge repair `.dart_tool/package_config.json` when it
contains paths from the other environment. For Flutter web, use the `chrome-integration` skill.

## Connect to the host bridge

Native toolchains and targets run on the host. The bridge serves one project configured at
startup and does not run arbitrary host commands. Edit the project in the mounted workspace.

1. From the workspace root, run `flutterctl test`, then `flutterctl status`. Check `app_name`
   before launching or interacting with the app.
2. If the bridge is not running, ask the user to start Workcell with `--with-flutter` or run
   `workcell start-flutter-bridge` on the host from the project directory. For a Flutter project
   in a workspace subdirectory, use `--flutter-project-dir ./app` from the workspace root.
   `--with-flutter` and `--with-chrome` are mutually exclusive. Use distinct ports for concurrent
   sandboxes (`--bridge-port` with `--with-flutter`).

`flutterctl` reads `.workcell/flutter-config.json` from the current directory. The file can
include `target` and `run_args` as well as connection details. `FLUTTER_BRIDGE_URL` and
`FLUTTER_BRIDGE_TOKEN` override the corresponding connection settings. Don't dump the file
or print the token. A failed `flutterctl test` can mean authentication failed rather than
that the bridge is unreachable.

If the host bridge is running stale code, use `flutterctl restart-bridge`, wait briefly, then
recheck with `flutterctl test`. Restart stops the managed Flutter session and keeps the bridge's
project and launch settings; don't restart a session you need to preserve.

## Launch or attach

Reuse an existing session if it is running the intended app on the right target. To launch,
use the exact ID from `devices`, such as `macos` or an iOS simulator UUID:

```bash
flutterctl devices
flutterctl launch --device <id>
flutterctl status
```

The host SDK is separate from the container SDK and must satisfy the project's Flutter and
Dart constraints.

For iOS setup, ask the user to check `flutter doctor -v` on the Mac, install a compatible iOS
runtime in Xcode, and boot the chosen device in Device Hub or Simulator. Don't use `--device ios`
as a platform selector.

For an iOS debug app started independently, run `flutterctl attach --device <simulator-uuid>`
**before** the user opens the app on that simulator. If the app is already running and discovery
stalls, ask the user to quit and reopen it while attach waits. If it still stalls, check
`flutterctl logs`, the UUID, the debug build, and any Local Network permission prompt.

- `launching` or `attaching`: waiting for Flutter to report a Dart VM service.
- `running` or `attached`: the VM service was reported. Check action support before interacting.
- `idle`: no managed Flutter session. `error`: check the status message and logs.

Use `flutterctl detach` to cancel a pending attach or stop the managed session before switching
targets. Use `launch` instead of `attach` when the bridge should start the app.

## Reload and capture

`flutterctl hot-reload` and `flutterctl hot-restart` return after sending the command, not after
rendering. Check `flutterctl logs` or wait for the expected UI before capturing or interacting.

Check `status.screenshot.available` before capture; screenshot support is separate from UI action
support. iOS screenshots capture the device screen. macOS desktop screenshots capture only the
app window and fail rather than falling back to a full-screen capture.

```bash
mkdir -p .workcell/artifacts/screenshots
flutterctl screenshot -o ".workcell/artifacts/screenshots/$(date +%Y%m%d-%H%M%S).png"
```

## Inspect and interact

Bridge UI actions support iOS Simulator and macOS desktop apps on macOS hosts only. In
`flutterctl status`, check that `ui_automation.ready` is true and `ui_automation.actions` lists
support for the action and selector. Support does not guarantee that an event will reach its target.

1. Inspect with `flutterctl inspect`, `flutterctl inspect --key <id>`, or
   `flutterctl inspect --text "Sign in"`. Prefer `tap --key` or `wait --key` when the app exposes
   a stable identifier. Use text selectors when inspection resolves the intended element.
2. Use `flutterctl wait --key <id> --timeout 10000` (milliseconds) or `wait --text` for expected UI
   state. A match does not prove the element is visible or tappable.
3. Use `flutterctl tap --x <x> --y <y>` only when the target point is known in the reported window
   coordinate space. Don't use coordinates to bypass a refused selector tap.
4. Focus the intended field before `flutterctl type "hello"`. On iOS, allow time for the keyboard
   and focus to settle. `flutterctl press enter` sends a key to the focused target.

Expose stable `Semantics(identifier: 'sign_in', child: ...)` IDs on controls that need automation.
`ValueKey` is not a bridge selector. If a macOS debug app isn't generating semantics, it can retain
an `ensureSemantics()` handle from `SemanticsBinding.instance` after initializing the widget binding.

**iOS Simulator:** Keep the selected device visible, unminimized, and focused in Device Hub or
Simulator. Don't switch devices during dispatch. If status reports no matching window, show the
selected device and recheck status; `inspect` and `wait` don't require an input window.
`inspect` and `wait` use VM-service semantics for keys and the Flutter inspector for text.
Inspected rectangles use `flutter-logical-points`; explicit taps use `simulator-window-points`
from the top-left of `status.ui_automation.screen.simulator_window`. Use `flutterctl ios-map` for
current mapping estimates instead of reusing Flutter points or screenshot pixels. Device Hub
rejects selector taps mapped outside the simulator display; bring the element into view.

**macOS desktop:** Explicit taps use `app-window-points` from the top-left of the window in
`status.ui_automation.screen.app_window`. Keep the window visible and unobstructed. `--key`
selectors use Flutter semantics; text selectors can use Accessibility or Flutter inspector data.

`flutterctl scroll --move down` sends Page Down, `--move up` sends Page Up, and `--move top` sends
Home. Focus the intended scrollable and verify movement. Home may do nothing; try Page Up instead.
A successful tap reports dispatch, not an app response. Check for the expected change with
inspection or a screenshot before retrying.

## Troubleshoot

- **Launch, attach, or reload fails:** Start with `flutterctl status` and `flutterctl logs`.
  Check the host Flutter SDK and device when Flutter itself fails. A missing native toolchain in
  container `flutter doctor` is expected; check on the host for native builds.
- **Bridge commands fail to connect:** Check the host process, URL, and credentials. If present,
  check the mounted `$FLUTTER_BRIDGE_LOG_FILE`; otherwise ask the user to check the host bridge
  log (default `/tmp/flutter-bridge.log`).
- **Input or window capture fails:** Check the selected visible window and ask the user to check
  host Accessibility permissions for input and Screen Recording permissions for window capture.
  See `flutterctl ios-map` for iOS coordinate diagnostics.

Use `flutterctl <command> --help` for command options.
