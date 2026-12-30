# CLAUDE.md

Guidance for Claude Code working in this repo.

A macOS menu bar app that streams [BFF.fm](https://bff.fm/), San Francisco
community radio. Public repo: `github.com/csmb/menu-bar-frequencies-forever`,
with the notarized DMG attached to each release.

- **Spec:** `docs/superpowers/specs/2026-08-16-menu-bar-frequencies-forever-design.md`
  — the binding authority for anything it and the plan disagree on, *except*
  where it is marked **Superseded**. The shipped app has moved past it in
  several places — not `MenuBarExtra`, no dimmed icon, notarized distribution,
  auto-reconnect, a fuller dropdown — each annotated where it happens.
- **Plan:** `docs/superpowers/plans/2026-08-16-menu-bar-frequencies-forever.md`
  — how it was built. Contains a few errors the spec does not (see History).

## Build

SwiftPM only, no Xcode project. `BFFCore` holds everything; `BFFMenuBar` is a
one-line executable calling `BFFMenuBarApp.main()`.

```sh
make app      # $BUILD_DIR/BFF.FM – Menu Bar Frequencies Forever.app
make install  # copies it to /Applications
make dmg      # drag-to-install disk image, in $BUILD_DIR
make test     # 127 tests, 3 of them env-gated measurements that skip
```

**`make test` builds under `$BUILD_DIR/test-build`, off iCloud.** Since Xcode
27, SwiftPM code-signs the `.xctest` bundle, and inside this folder iCloud
stamps it first, so a plain `swift test` here fails with the same "detritus not
allowed" error described below. Use `make test`, or pass `--scratch-path`
somewhere outside iCloud. `swift build` and `swift build -c release` still work
in place — the executable is not a bundle — so `make app` and `make dmg` are
unaffected.

Keep the build at **zero warnings** and the suite green. `Makefile` recipes
need tab indentation. The app name contains spaces, so every path built from it
stays quoted; `Makefile` keeps it in `NAME`/`APP`/`DEST` for exactly that
reason.

**Build output lives outside the repo, under `$BUILD_DIR`** (default
`~/Library/Caches/menu-bar-frequencies-forever`, set in the `Makefile` and
exported to the scripts). This repo is in iCloud Drive, whose file provider
stamps `com.apple.FinderInfo` on the built `.app` and re-adds it within a second
of any strip; codesign refuses to sign or `--strict`-verify a bundle carrying it
("resource fork, Finder information, or similar detritus not allowed"), so the
whole assemble/sign/notarize/staple path — and the DMG — must stay off iCloud.
Signing in place was measured losing the race outright. Override with
`make BUILD_DIR=/somewhere dmg`. Only a command-line override counts: a
`BUILD_DIR` exported in the shell is ignored on purpose, an empty one is
refused, and `make clean` removes only what this project writes there: the
`.app`, its `.dmg`s and `make test`'s `test-build`. It used to `rm -rf` the
whole directory, whatever that was.

**Never write `cmd | grep -q` in these scripts.** They run under `set -o
pipefail`, where `grep -q` exits on its first match, the producer dies of
SIGPIPE writing into the closed pipe, and the pipeline reports 141 — so the
test reads *false precisely when it matched*. This shipped once: `make dmg`
silently skipped notarization and printed the ad-hoc warning over a correctly
signed app. Capture first, match in the shell: `out="$(cmd 2>&1 || true)"`,
then `[[ "$out" == *needle* ]]`. Same trap applies to `awk '{…; exit}'` — see
`Scripts/developer-id.sh`, which drains its input on purpose.

## Architecture

`AppDelegate` → `StatusItemController` (AppKit) owns an `NSStatusItem` and an
`NSPopover`; `MenuView` (SwiftUI) is its content. `AppModel` bridges
`PlayerController` (AVPlayer) and `NowPlayingService` (polling).

**Not `MenuBarExtra`, deliberately.** That scene keeps a private notion of
whether its panel is showing and exposes no way to change it, so every route to
dismissing it desynced that state and cost the user a second click. Five
approaches failed — `orderOut`, `performClick`, `close`, a delayed resync, and
`hidesOnDeactivate` (which stopped the panel opening at all, an `.accessory`
app never being "active"). An `NSPopover` with `.transient` behaviour owns its
own presentation, closes itself on an outside click, and anchors under the
button — which also removed ~100 lines of hand-centring.

**The entry point is AppKit too, not a SwiftUI `App`.** `BFFMenuBarApp.main()`
runs `NSApplication` with `AppDelegate` and a one-item main menu that exists
only to give ⌘Q. A SwiftUI `App` must declare a scene, and the only one this
app had to declare was an empty `Settings`. On macOS 27 that blank window
opened by itself whenever the app was launched from Finder or `open` — a first
launch from the disk image greeted people with it — and ⌘, opened it any time.
A launch as a login item did not, which is why 1.2 never showed it here.
SwiftUI still draws the dropdown, through `NSHostingController`.

**The popover keeps one hosting controller for the app's life**, so SwiftUI's
`onAppear` fires *once, ever*. Anything that must happen on each open belongs
in `AppModel.dropdownWillOpen()`, called from `popoverWillShow`. A `@State`
page here silently stopped resetting and the dropdown reopened into settings.
The Launch at Login toggle fell into the same trap: read once when the view
was built, it went on showing on after the setting was turned off in System
Settings. `LoginItem` now holds it and is refreshed on every open.

## Testing

The spec scoped unit tests to `NowPlaying` decoding and poll gating; the suite
has since grown to cover whatever can be driven in-process: the reconnect
state machine (through `transition(to:)` and an inert fake player), the URL
trust check, schedule and show-page parsing, slugs, the icon's rendered
pixels, how artwork requests identify us, and clicks on the real dropdown
(`MenuClickTests`). How views look is still verified by screenshot, and real
playback by the env-gated live tests.

Make a test isolate what it claims. "The animation frames differ" passed while
the rock sat perfectly still, because the equalizer bars differ between every
pair — the real test compares the rock's half of the frame alone. Likewise the
clipped-bar test reads rendered pixels, because the arithmetic that produced
the bug would have produced the same wrong assertion.

The fake player is part of that. A bare `AVPlayer()`, told to play, reports
`.waitingToPlayAtSpecifiedRate` — it has no item — which `PlayerController`
reads as a stall, so a reconnect test reached `.reconnecting` on the watchdog
alone, with or without the code it was named for. `ReconnectTests` hands the
controller an `InertPlayer` whose `play()` does nothing.

Five more could not fail for the reason in their names. The idle-icon test
compared a frame with a crop of itself — different sizes, never equal, whatever
was drawn — and now reads the bars' own pixels. The stop-during-the-gap test
used a ten-second gap, so no leftover retry could have fired in time to be
seen. And a test cannot see a cancel that a guard makes redundant: the watchdog
and the retry both check the state before acting, so the watchdog "cancels"
tests passed with the cancels deleted. Those are named for the outcome they can
see now. Where a cancel does change behaviour — a fresh watchdog for the next
stall — `testStallAfterPlayingIsStillBounded` fails without it. **Plant the bug
a test is named for and watch it fail before trusting the name.**

**Mute before testing playback** (`set volume output muted true`) and restore
the previous setting afterwards. Audio has started unintentionally more than
once.

## Licence and the station

The code is MIT licensed. **That covers the code only** — the repo also ships
BFF.fm's Cool Rock artwork, which the station has under no explicit licence and
which is therefore not ours to sublicense. The README says so; keep the two
distinct if the licence is ever revisited, and do not let a tidy-up fold the
artwork into the MIT grant.

Open with the station, introduced by email on 2026-08-17: whether the Cool Rock
may be used at all, whether the name may lean on theirs, and whether reading a
show's page for its `/people/` links is welcome. Their answer may mean changing
the icon, the app name, or `ShowDirectory`.

## History worth knowing

The plan contains three defects the spec does not: an `AVPlayer.TimeControlStatus`
case that does not exist, a fallback string the spec contradicts, and a static
icon where the spec asks for a spinner. Treat plan code blocks as drafts.

**The spec is stale wherever it is annotated Superseded, and it is annotated
wherever it is stale.** The first two departures were `MenuBarExtra`, where the
app uses `NSStatusItem`/`NSPopover`, and a desaturated, dimmed icon while
stopped, where it stays full colour and shows play as motion. Distribution,
reconnect, polling backoff, the dropdown's contents, the app_id and artwork
loading followed. The README described the dimmed behaviour for a day after it
stopped being true — prose about the icon is worth checking against
`StatusIcon.swift`, which is short and states its own intent.

Layout has been iterated on with the user against browser mockups rather than
guessed. Motion and layout options are easier to settle by publishing an
interactive artifact than by describing them.

## Where the detail lives

Moved out of this file. The rules load by themselves when a session opens a
file they name; the skills are there to invoke. Notes elsewhere that point to
"CLAUDE.md, Distribution" or "Verifying UI changes" mean the skills below.

- `.claude/rules/bff-api.md` — BFF.fm's APIs, being a good guest, what the app
  stores, link slugs. Read before touching a request, URL, polling or reconnect.
- `.claude/rules/swiftui-appkit.md` — SwiftUI/AppKit gotchas already paid for.
  Read before changing a view, the status item, the icon or the player.
- `.claude/rules/disk-image.md` — the disk image window, the app icon crop and
  the timestamp retry. Read before changing the DMG or signing scripts.
- `.claude/skills/verify-ui/SKILL.md` — Verifying UI changes. Use before
  saying a view, a click target or playback works.
- `.claude/skills/release/SKILL.md` — Distribution — current state: signing,
  notarization, `make dmg` and `make release`, credentials, the certificate.
  Use for a release, or when signing or Gatekeeper fails.
