# Changelog

What each released version of `botmaker-session` changes, in a few bullets. `ROADMAP.md` stays the detailed
engineering log; this is the short answer, and it is what `release.sh` publishes as the GitHub Release body.

**`release.sh` refuses to cut a version with no section here** (`check_changelog`, decide pass, before
anything is tagged). If the top section still says `## [Unreleased]`, rename it to the version being cut and
date it.

Sections are `## [x.y.z] — YYYY-MM-DD`, newest first.

## [0.12.1] — 2026-12-23

### Changed

- Built against botmaker-shared 0.14.1 (was 0.14.0).

## [0.12.0] — 2026-12-21

### Changed

- Built against botmaker-shared 0.14.0 (was 0.13.0).

## [0.11.0] — 2026-12-14

### Changed

- Built against botmaker-shared 0.13.0 (was 0.12.0).

## [0.10.0] — 2026-11-30

### Changed

- Built against botmaker-shared 0.12.0 (was 0.10.1).

## [0.9.1] — 2026-11-22

### Changed

- Built against botmaker-shared 0.10.1 (was 0.10.0).

## [0.9.0] — 2026-11-21

### Changed

- Every file states its license and copyright by REUSE (`REUSE.toml`, `LICENSES/`), every Java source starts with
  its SPDX header, and the `reuse` workflow checks both on each push.
- Licensed under PolyForm Noncommercial 1.0.0, copyright LiQiyeDev: free for any noncommercial use, commercial use
  needs a license from LiQiyeDev. Releases up to v0.8.0 stay CC0 1.0.
- Built against botmaker-shared 0.10.0 (was 0.9.0).

## [0.8.0] — 2026-11-16

### Changed

- Built against botmaker-shared 0.9.0 (was 0.8.1).

## [0.7.1] — 2026-11-13

### Changed

- Built against botmaker-shared 0.8.1 (was 0.8.0).

## [0.7.0] — 2026-11-10

### Changed

- **No emulator app gets a private display, Waydroid included** (2026-11-09): `LaunchIsolation.check` refuses it
  with `NO_CHILD_COMMAND` and the run uses the desktop launch, which reaches Waydroid over ADB under a headless
  gamescope. `runnableLadder(spec, w, h)`, the "install gamescope" refusal, `PrivateLaunch`'s Waydroid sizing and
  host-container stop, and `optionsFor`'s unmanaged emulator display are gone.
- Adopting a display whose X socket is gone (a killed Studio's `:N`) returns at once with one line, instead of spawning display agents that each log a failure.
- Built against botmaker-shared 0.8.0 (was 0.6.1).

## [0.6.1] — 2026-11-01

### Changed

- Re-released with the macOS CI jobs moved to `macos-15`, since the `macos-14` runner images retire on 2026-11-02 and their brownout cancelled the macOS package leg of Studio's v1.11.0 tag. No source changes since v0.6.0.

## [0.6.0] — 2026-11-01

### Fixed

- A single-instance launcher in another private display refuses the launch (`LAUNCHER_IN_OTHER_SESSION`): Steam in
  Balatro's display took TrackMania's launch and started it there, and the new display mapped no window
  (2026-10-30). `SessionReaper.stopSession` closes that display on request.
- A display number reused by the next session is no longer torn down with the old one: a session's members are its
  own processes by session id, not every process naming the display (the old teardown killed the new Steam), and a
  session stopped on request keeps its id from the next.
- What a session runs leaves no crash report: it runs under `prlimit --core=1`, so a `bwrap` or `steamwebhelper`
  dying at teardown no longer pops "service crashed" notifications.
- `BackgroundLauncher.adopt` with a session id rejoins that session's display after a reload even when the window it
  remembered is gone (Hades II's Steam sign-in window).
- A private display survives a plugin reloaded in place. The reloaded copy's first session took the old copy's id
  (its count started at 1 again) and its orphan sweep took the old copy's live session for abandoned: the game died.
  A new session now skips an id systemd still knows, and the sweep spares a session of this JVM whose display runs.
- A launch form whose window is late is stopped before the next form runs: the next one was refused its unit name
  ("Unit …-app.scope was already loaded"), so Steam's `flatpak run` form never ran.

No source changes since v0.5.0; re-released for updated upstream pins (shared v0.5.1, whose Heroic titles decode
their escapes).

## [0.5.1] — 2026-10-25

No source changes since v0.5.0; re-released for updated upstream pins (shared v0.5.1, whose Heroic titles decode
their escapes).

## [0.5.0] — 2026-10-25

No source changes since v0.4.0; re-released for updated upstream pins.

### Fixed

- **A private session's live frames cross through shared memory** (`RemoteDisplay.grabWindow`): the display agent
  grabs the window on `:N` through MIT-SHM, as the desktop does, and writes each frame into a file in `/dev/shm`
  both processes map; the pipe carries only its sequence and size. 2 ms a frame where the pipe took 19 ms
  (1219×654 on Xephyr). The file is deleted as soon as Studio maps it, and by the agent on close and at exit. An
  agent too old for it is read down the pipe.
- **A capture over the pipe travels as raw pixels**, not PNG: the agent spent ~250 ms deflating a 1080p frame.
  An older agent still answers PNG, which is still read.

- `LaunchIsolation.setupCheck`: the verdict from what is installed only, without the running-launcher probe, for a
  picker greying a place.
- **A menu app in a private display is waited for**: `gtk-launch` hands the app to systemd and exits 0; a clean
  exit now keeps waiting for the window instead of giving up at once.
- **GTK, Qt, SDL and Electron apps draw on the session's X display** (`NestedSession.PREFER_X11`), not on
  gamescope's Wayland where no window was found; Wayland-only clients keep the socket.
- **The refusal names the launcher actually open** (`LaunchIsolation` asks `HostLauncherProbe.refusalMessage(spec)`).

### Changed

- **A copy of the game already on the desktop is stopped by what proves it running** (`Launcher.stopOnHost`): a
  Steam game's `AppId=…`, a Lutris game's title. It was stopped by its file name, which for a Steam game is its
  app id and stopped nothing.
- **A private launch of an emulator app finds a phone by its serial** (`EmulatorInstances.find`), then by name.

## [0.4.0] — 2026-10-23

### Fixed

- **A private session's live frames cross through shared memory** (`RemoteDisplay.grabWindow`): the display agent
  grabs the window on `:N` through MIT-SHM, as the desktop does, and writes each frame into a file in `/dev/shm`
  both processes map; the pipe carries only its sequence and size. 2 ms a frame where the pipe took 19 ms
  (1219×654 on Xephyr). The file is deleted as soon as Studio maps it, and by the agent on close and at exit. An
  agent too old for it is read down the pipe.
- **A capture over the pipe travels as raw pixels**, not PNG: the agent spent ~250 ms deflating a 1080p frame.
  An older agent still answers PNG, which is still read.

- `LaunchIsolation.setupCheck`: the verdict from what is installed only, without the running-launcher probe, for a
  picker greying a place.
- **A menu app in a private display is waited for**: `gtk-launch` hands the app to systemd and exits 0; a clean
  exit now keeps waiting for the window instead of giving up at once.
- **GTK, Qt, SDL and Electron apps draw on the session's X display** (`NestedSession.PREFER_X11`), not on
  gamescope's Wayland where no window was found; Wayland-only clients keep the socket.
- **The refusal names the launcher actually open** (`LaunchIsolation` asks `HostLauncherProbe.refusalMessage(spec)`).

### Changed

- **A copy of the game already on the desktop is stopped by what proves it running** (`Launcher.stopOnHost`): a
  Steam game's `AppId=…`, a Lutris game's title. It was stopped by its file name, which for a Steam game is its
  app id and stopped nothing.
- **A private launch of an emulator app finds a phone by its serial** (`EmulatorInstances.find`), then by name.

## [0.3.0] — 2026-10-18

### Added

- **A holder can join a display it lost.** `Sessions.adopt(display, window, backend)` and
  `BackgroundLauncher.adopt(…)` hold a live private display someone else brought up, as a `PrivateSession` (an
  `AdoptedSession` now is one). `stop()` lets go of it and leaves the game running. A plugin reloaded in place
  rejoins the game its old copy launched instead of being refused a second launch.

### Fixed

- **Quitting the app closes its private displays**: a shutdown hook stops every `BackgroundLauncher`, so the game,
  gamescope and its launcher no longer outlive Studio and refuse the next launch.

### Changed

- **A private display's windows keep their process and class** across the display agent (two fields appended
  to a window line; an older line still reads), so the game's window can be proved there too.

### Build

- **JitPack builds with `.jitpack/build.sh`**, the umbrella's `tools/jitpack/build.sh`: Maven 3.9.9 and every
  dependency from Google's mirror of Maven Central first, with backoff and Maven's 429 retry, so Central's
  `429 Too Many Requests` no longer loses a tag. The statx shim comes with it.

### Changed

- `SessionBackends.SizeSource.PROJECT` is `BOT`: a private display's size is the bot's screen size
  (`Sdk.screen()`), and the size line and the fixed-size note say so.

### Added

- A manual `macos` CI job (Actions tab) runs the suite on Apple Silicon, the first step of the macOS port.
- A game VM's session runs a macOS guest (shared's Tart, on a Mac): a launch goes through
  `GuestLaunch.macCommand`, and no Windows window list is started, so the bot's window is the whole screen.

### Changed

- JitPack builds with a Maven 3.9.9 the build downloads itself as well as its own JDK: a broken builder's
  Maven could not start.

## [0.2.3] — 2026-10-12

### Build

- **JitPack builds with `.jitpack/build.sh`**, the umbrella's `tools/jitpack/build.sh`: Maven 3.9.9 and every
  dependency from Google's mirror of Maven Central first, with backoff and Maven's 429 retry, so Central's
  `429 Too Many Requests` no longer loses a tag. The statx shim comes with it.

### Changed

- `SessionBackends.SizeSource.PROJECT` is `BOT`: a private display's size is the bot's screen size
  (`Sdk.screen()`), and the size line and the fixed-size note say so.

### Added

- A manual `macos` CI job (Actions tab) runs the suite on Apple Silicon, the first step of the macOS port.
- A game VM's session runs a macOS guest (shared's Tart, on a Mac): a launch goes through
  `GuestLaunch.macCommand`, and no Windows window list is started, so the bot's window is the whole screen.

### Changed

- JitPack builds with a Maven 3.9.9 the build downloads itself as well as its own JDK: a broken builder's
  Maven could not start.

## [0.2.2] — 2026-10-10

### Changed

- JitPack builds with a Maven 3.9.9 the build downloads itself as well as its own JDK: a broken builder's
  Maven could not start.

## [0.2.1] — 2026-10-10

No source changes since v0.2.0, which never built on JitPack: its JDK download step failed, and a tag that
built `Error` stays broken. This is v0.2.0 as it was meant to resolve.

### Changed

- JitPack builds with a Temurin 25 the build downloads itself, retried in a shell loop any builder's curl runs.

## [0.2.0] — 2026-10-10

### Changed — breaking
- **One door to a session: `Sessions`.** `startPrivate(SessionOptions)` returns a `PrivateSession` (a
  `DesktopSession` that also answers its backend, its host window and `closeIfDead`); `offered()` adopts the
  display a parent process handed over (`handoffArguments`); `host()` is the real desktop; `reapOrphans()`
  sweeps what a crashed process left. Nothing outside `impl` imports `impl` any more but `Sessions`.
- `NestedSession.Backend` → `SessionBackend`, `NestedSession.Options` → `SessionOptions`, both in the root package.
- `DesktopSession` loses `pointer()`/`keyboard()` (with `SessionPointer`, `SessionKeyboard`,
  `input.ControllerPointer`, `input.ControllerKeyboard`): every consumer already drove `controller()` under
  `PointerPolicy`. It gains `displayName()`.
- `ActiveSession` is gone: the session a bot drives is the bot runtime's to hold (the SDK's `BotSession`).
- `SessionBackends.availableBackendFor` is gone; callers ask `isAvailable` and stop with the install command.
- `SessionHostWindow` moved from `impl` to `display`. `NestedSession` is split: keeping the host window out of
  sight is `impl.HostWindowHider`, launching into the session and waiting for its window `impl.PrivateLaunch`, and
  the live-session registry the orphan sweep spares lives in `SessionReaper` (`claim`/`release`/`reapOrphans()`).
- `launch.LaunchIsolation` and `display.GamescopeHost` moved in from botmaker-shared.

### Added
- **A bot runs in a Linux game VM on a display of its own.** `Sessions.startVm` on a Linux VM opens a
  `LinuxDisplay` once the guest is up; the session's screen, windows, launch, running and stop are that
  display's. Several bots then share the VM, and closing a session ends its display and game.
  - `VmMachine.signedIn(started)` replaces `listWindows()`: a Windows guest starts its window list and keeps its
    own screen; a Linux guest opens the display.
  - `VmMachine.launch(spec)` replaces `run(command)`.
  - `Connection.runsNothing()`: a new display, like a VM just booted, runs no game yet. When a display drops
    while the VM runs, the session opens another and starts its game again.
- **`DesktopSession.running(spec)` and `stop(spec)`**: whether the game runs in the session, and ending it, where
  only the session can tell. The defaults are `RunState.UNKNOWN` and `false`, so the caller asks this computer.
  A game VM's session asks its guest (`VmMachine.game`). A VM that was shut down runs nothing, and a guest that
  can't be asked is `UNKNOWN`, with the reason logged.
  - A game VM's `launch` leaves a game that already runs there as it is, rather than start a second copy, and
    still starts it again after a guest restart. The guest isn't asked before the first launch into a VM the
    session booted.
  - Its `stop` then waits 3 s, so Steam sees the game end before the next launch.
- **A game VM's session lists the guest's windows.** Once the guest has signed in, and after each restart, the
  session starts the guest's window list (`VmMachine.listWindows`). Its `controller()` then returns the guest's
  windows from `getAllWindows`, so a bot finds and captures a window inside the VM. A list that can't be
  started is logged, and the whole screen stays the one window.
- **A game VM as a session: `Sessions.startVm(VmOptions)`.** On Windows, the game runs in a VM that Studio
  set up, and the bot drives the VM's screen over VNC: its clicks and keys reach the guest as hardware, and
  the user's own cursor stays free. The session starts the VM without a window if it isn't running and waits
  for its Windows to sign in. `launch` starts the game on the guest's desktop. When Windows restarts the guest
  (an update), QEMU ends (`-no-reboot`); the session starts it again, launches the game again, and its
  `controller()` follows the new connection. After five restarts in a row it reports `DEAD`. `close` leaves
  the VM running. A Steam or Epic launch whose launcher the guest lacks is refused before it runs, saying
  where to install it: Windows would only have offered to find an app for the link. Only a Windows restart
  starts the VM again: a VM shut down on purpose (its Start menu, Studio's *Shut down VM*, Task Manager)
  stays down, the session reports `DEAD`, and `DesktopSession.endedBecause()` says why.
- `display.BackendInstall`: the command that installs a missing gamescope or Xephyr on this distro (dnf, apt,
  pacman, zypper, read from `/etc/os-release`), run through `pkexec`; on an image-based system
  (`rpm-ostree`) the command to copy and restart after.
- `RoundTripLiveTest` and `WaydroidRoundTripLiveTest` (live, opt-in): a click at the pixel where a marker
  appears in the session's capture reaches the game at that pixel, on Xephyr, on gamescope, on the desktop
  (`-Dbotmaker.live.host=true`), and in Waydroid on a private display (`-Dbotmaker.live.waydroid=true`, which
  restarts Waydroid). `docs/display-pipeline.md` §3 has the results.

### Fixed
- Closing a gamescope session no longer flashes a black window on the desktop. Teardown stopped the game before the
  display server, so the server's window showed black in between, and teardown also un-minimized a hidden window
  just before it died. `close()` now minimizes the window first (`SessionHostWindow.withdraw`), and nothing shows it
  again.

### Changed

- The pom carries a real version and names shared's version, so a tag's pom says what it was built
  against; `.deps.env` is gone and JitPack runs a plain `mvn install` (umbrella
  `docs/refactor/43-real-versions.md`).
- Published as `com.github.BotMakerDev:botmaker-session` (was `com.github.LiQiyeDev`). Tags already built
  under the old groupId still resolve under it.

No source changes since v0.1.2; re-released for updated upstream pins.

### Changed

- Built against `botmaker-shared` 0.2.0, whose telemetry channel became two-way. No change of its own.

## [0.1.2] — 2026-10-01

### Changed

- Built against `botmaker-shared` 0.2.0, whose telemetry channel became two-way. No change of its own.

## [0.1.1] — 2026-09-29

No source changes since v0.1.0; re-released for updated upstream pins.

No source changes since v0.0.20; re-released for updated upstream pins.

No source changes since v0.0.19; re-released for updated upstream pins.

No source changes since v0.0.18; re-released for updated upstream pins.

No source changes since v0.0.17; re-released for updated upstream pins.

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.1.0] — 2026-09-29

No source changes since v0.0.20; re-released for updated upstream pins.

No source changes since v0.0.19; re-released for updated upstream pins.

No source changes since v0.0.18; re-released for updated upstream pins.

No source changes since v0.0.17; re-released for updated upstream pins.

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.20] — 2026-09-27

No source changes since v0.0.19; re-released for updated upstream pins.

No source changes since v0.0.18; re-released for updated upstream pins.

No source changes since v0.0.17; re-released for updated upstream pins.

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.19] — 2026-09-23

No source changes since v0.0.18; re-released for updated upstream pins.

No source changes since v0.0.17; re-released for updated upstream pins.

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.18] — 2026-09-21

No source changes since v0.0.17; re-released for updated upstream pins.

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.17] — 2026-09-19

No source changes since v0.0.16; re-released for updated upstream pins.

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.16] — 2026-09-18

No source changes since v0.0.15; re-released for updated upstream pins.

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.15] — 2026-09-18

No source changes since v0.0.14; re-released for updated upstream pins.

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.14] — 2026-09-17

No source changes since v0.0.13; re-released for updated upstream pins.

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.13] — 2026-09-16

### Changed

- **Repinned onto the current `botmaker-shared`.** No source in this module changed since `0.0.12` — `HEAD`
  is that tag. What moves is `.deps.env`'s `SHARED_TAG`, which `jitpack.yml` injects and
  `flatten-maven-plugin` bakes into the published pom, so a consumer resolving this artifact gets the
  shared release it was built against rather than the previous one. That pin is the whole content of this
  release, and it is why a `--shared` release forces a `--session` one.

## [0.0.12] — 2026-09-04

- **The pin `0.0.11` added was itself unbuildable on JitPack**, so that tag is missing too.
  `maven-compiler-plugin` raised its own Maven prerequisite to 3.6.3 in 3.12.0 and JitPack's Maven is
  older, so 3.13.0 failed with `requires Maven version 3.6.3`. Pinned to **3.11.0**, the version
  `botmaker-shared` has always used. Use `0.0.12`; `0.0.11` was never published.

## [0.0.11] — 2026-09-04

- **Resolvable from JitPack again.** `v0.0.10` was published and never built: this pom did not pin
  `maven-compiler-plugin`, and JitPack's Maven defaults it to **3.1** — a version that predates
  `maven.compiler.release` (3.6), ignores it and falls back to `source 5`:

  ```
  [ERROR] Source option 5 is no longer supported. Use 8 or later.
  ```

  It broke on 2026-09-02, with the move to Java 25, and took the SDK with it: a bot resolving
  `botmaker-sdk` got `Could not find artifact com.github.LiQiyeDev:botmaker-session`. The session stack
  itself is unchanged — this tag publishes what `v0.0.10` was meant to.

## [0.0.10] — 2026-09-02

- **Compiled for Java 25 (LTS).** A consumer needs a 25 runtime; the session stack itself is unchanged.

## [0.0.9] — 2026-09-02

_Nothing yet._

## [0.0.8] — 2026-08-22

- Build fix only: `flatten-maven-plugin` pinned to 1.4.1. 1.6.0 needs a Maven newer than JitPack's, so
  v0.0.7's own build never produced an artifact.

## [0.0.7] — 2026-08-22

- **The published pom names a real shared tag.** It declared `botmaker-shared:0.0.0-SNAPSHOT`, which resolves
  on a dev box and nowhere else; the pom is now flattened at publish time with the pinned tag baked in, and
  the JitPack build *requires* `SHARED_TAG` rather than defaulting it.

## [0.0.6] — 2026-08-22

- Re-tagged so JitPack rebuilt it against a new shared. No source change.

## [0.0.5] — 2026-08-21

- Re-tagged so JitPack rebuilt it against a new shared. No source change.

## [0.0.4] — 2026-08-21

- **The session encodes its own screen as H.264**, in one codec pass per preview frame, with JPEG as the
  floor — and the encoder is aimed at the surface that actually has pixels rather than at the root window
  (under gamescope the root is never it).
- **The pilot's picture has a number**: a per-stage fidelity probe, so a degraded stream is attributable
  rather than argued about.
- **Waydroid runs on a display nobody else gets to resize**, at the resolution the project asked for, and a
  launch prepares the host before it builds an argv.
- A session says whether its pixels are on X11; the driven-window sync stopped recursing into itself; the
  scale filter that was not scaling now scales, and `:N` has a cursor.
- The shared tag is pinned in `.deps.env` instead of guessed.

## [0.0.3] — 2026-08-04

- CI only: one `ci.yml` per repo, compile-only.

## Earlier

v0.0.2 and below predate this file — the module was extracted from `botmaker-shared` in 2026-07.
`ROADMAP.md` has the dated log.
