---
paths:
  - "Sources/BFFCore/*View*.swift"
  - "Sources/BFFCore/Artwork.swift"
  - "Sources/BFFCore/StatusIcon.swift"
  - "Sources/BFFCore/StatusItemController.swift"
  - "Sources/BFFCore/PlayerController.swift"
  - "Scripts/build-app.sh"
  - "Tests/BFFCoreTests/MenuClickTests.swift"
  - "Tests/BFFCoreTests/RoutePickerTests.swift"
  - "Tests/BFFCoreTests/VolumeTests.swift"
  - "Tests/BFFCoreTests/StatusIconTests.swift"
  - "Tests/BFFCoreTests/ReconnectTests.swift"
  - "Tests/BFFCoreTests/PlayerControllerTests.swift"
---

# SwiftUI/AppKit gotchas already paid for

- `.frame(maxWidth: .infinity)` on a `Button` widens the *frame*; the control
  stays intrinsically sized and centred. Put it on the label.
- `.fixedSize()` propagates up and defeats an ancestor's width constraint. Put
  the full-width content in an `overlay` so it cannot stretch its parent.
- An SF Symbol alone in a `.borderless` button has a ~12×2pt hit area. Give it
  an explicit frame and `contentShape`.
- `Bundle.module` `fatalError`s outside the bundle, so `StatusIcon` tries
  `Bundle.main` first and the app ships `coolrock.svg` in `Contents/Resources`.
  **Verify bundle changes with `.build/` moved aside** — otherwise the SwiftPM
  accessor's absolute fallback path masks the failure.
- The status item is a fixed width. Resizing it on play/stop shoves the menu
  bar around and drags the open popover sideways.
- **`UserDefaults.double(forKey:)` answers 0 for a key nobody has written.**
  Read the volume that way and every fresh install starts silent, presses
  Play, hears nothing and concludes the app is broken. `PlayerController`
  checks `object(forKey:)` for presence and falls back to full; there is a
  test named after that failure.
- **`play()` builds a new `AVPlayer` every time**, to rejoin the live edge —
  and a new player starts at full volume. Anything that must survive a
  stop/play cycle has to be re-applied there, not just set once. Auto-reconnect
  and wake-from-sleep rebuild through the same path with nobody pressing
  anything, so the list of re-applied things is load-bearing: today it is
  exactly the volume, re-applied in `open()`.
- **Clipping is for drawing, not for clicks.** `.clipShape` and `.clipped()`
  hide whatever overhangs a frame, but the overhang still catches clicks. Art
  scaled to fill that isn't square overhangs its square, and a 480×640 show
  photo lay invisibly over the rows above it: the show name, the DJ and "…"
  were all dead, in 1.2 as well. `ArtworkView` takes no clicks at all
  (`allowsHitTesting(false)`), and `MenuClickTests` pins it.
- **A live stream can end.** When Icecast or its CDN closes the connection
  cleanly — a source restart, a relay recycling listeners — AVPlayer plays out
  its buffer, posts `didPlayToEndTime` and pauses: no error, no stall.
  `PlayerController` treats that notification as a drop. Unobserved, it left
  the app in `.playing` over silence, never reconnecting. `.paused` on its own
  stays ignored; `stop()` and `fail()` own those transitions.
- **Never set `AVRoutePickerView.player` on macOS.** It is the obvious wiring
  and it shipped here once: the picker's checkboxes toggled and the audio
  never left the Mac (Apple Developer Forums threads 708248 and 744128, no
  acknowledgment from Apple). With `player` left nil the picker routes the
  app's CoreMedia audio as a whole — which is our one AVPlayer, works with
  HomePods, and needs no re-applying across rebuilds. `RoutePickerTests` pins
  `player == nil`; the caveats that come with app-scoped routing are that
  nothing can read or set the route programmatically, and `AVPlayer.volume`
  may not govern AirPlay output.
