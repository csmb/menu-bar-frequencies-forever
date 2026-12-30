---
name: verify-ui
description: "How to check a UI or playback change in this menu bar app for real: screenshot and measure rather than eyeball; why the NSPopover cannot be counted as a window or clicked through System Events or CGEvent; proving that something can be clicked with MenuClickTests; judging playback headless from status-icon captures or the env-gated live tests; and driving PlayerController against a local Icecast-style server with no sound and no station. Use when verifying a change to the dropdown, the status icon, a click target, or playback and reconnect behaviour, before saying it works."
---

# Verifying UI changes

Screenshot and measure; do not eyeball. Geometry comes from
`osascript … position/size of menu bar item 1 of menu bar 2`.

**The popover is not an accessibility window.** It cannot be counted with
`count of windows` (that returns 0 while it is plainly visible) and cannot be
clicked via System Events, which targets the frontmost app — attempts land in
whatever is behind it. Coordinate clicks with CGEvent work but are fragile,
because the popover auto-dismisses whenever anything takes focus; several
strayed into the user's browser. Prefer: one bash invocation, no intervening
`osascript`, and a screenshot diff to confirm the popover is open *before*
clicking anything. Even that is not enough to press a button: a CGEvent click
at coordinates verified to be inside the confirmed-open popover has dismissed
it without the button firing. To check playback headless, skip the mouse. The
status icon animates while the player is active, so two icon-region captures
~0.7s apart differ when it is — but active includes connecting and
reconnecting, so a diff proves the player is trying, not that sound is coming
out. The env-gated live tests (`LIVE_RECONNECT=1`, `MEASURE_TIME_TO_AUDIO=1`)
exercise the real stream with no UI at all.

**To test that something can be clicked, use `MenuClickTests`.** It hosts the
real `MenuView` in a borderless, non-activating panel far off screen and hands
it clicks with `window.sendEvent`. That steals no focus, sends no stray clicks
into other apps, and needs no accessibility access. Its baseline test —
clicking "…" opens More with nothing in the way — is what shows the harness
still delivers clicks, so keep it passing. It found the overhanging-artwork
bug in `.claude/rules/swiftui-appkit.md`, which the live popover never let
anyone click their way to.

To exercise `PlayerController` end to end without sound and without the
station, point `BFFAPI.stream` — in a scratch copy — at a local Icecast-style
server: `HTTP/1.0 200`, `Content-Type: audio/mpeg`, no Content-Length, paced
at about 16KB/s, then a clean close. Serve silence (`lame -b 128` over a WAV
of zeros) and inject a defaults suite with `streamVolume` 0. AVFoundation
opens two connections at the start, a probe and then the stream. That is how
the stream-end and per-drop reconnect behaviour was verified.
