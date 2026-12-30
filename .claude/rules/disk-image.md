---
paths:
  - "Scripts/make-dmg.sh"
  - "Scripts/dmg-background.swift"
  - "Scripts/app-icon.swift"
  - "Scripts/codesign-retry.sh"
  - "Scripts/build-app.sh"
---

# The disk image window

Icon positions, window size and backdrop live in the image's `.DS_Store`, which
only Finder writes — hence the writable image, the AppleScript, and the
compress-afterwards dance in `make-dmg.sh`. Three things about it cost real
time to establish, all measured rather than assumed:

- **Finder accepts `set background picture` and does not paint it.** No error;
  the live window stays white. It *does* write `backgroundImageAlias` into
  `.DS_Store`, and the backdrop appears when the finished image is mounted.
  Judge this step by mounting the built DMG, never by the window on screen —
  `strings … /.DS_Store | grep backgroundImage` confirms it directly.
- **`bounds` is the window frame, not its content.** The chrome takes 34pt of
  title bar and 26pt of status bar, so a 560×400 frame yields 560×340 of usable
  area. `set statusbar visible to false` is accepted and ignored.
- **Finder draws the backdrop at natural size, anchored top-left.** So an image
  taller than the content crops harmlessly while a shorter one leaves a white
  band. `dmg-background.swift` therefore renders 420pt tall for a 340pt area
  and keeps everything meaningful in the top 340.

- **Pin every view option you care about; `.DS_Store` captures this Mac's
  Finder defaults and ships them to everyone.** Icon preview was left to
  inherit and came out `true`, which made the Applications icon draw correctly
  and then get replaced by a generated preview of the link itself — 13 bytes,
  nothing to render — leaving an empty dotted outline on other machines while
  looking fine here. Read back what shipped with
  `shows icon preview of icon view options of container window`.

The arrow lines up because `dmg-background.swift` and the AppleScript read the
same icon coordinates. Change one and you must change the other.

A blank icon that **flashes correct first** is being overwritten, not failed to
resolve. That distinction was the whole diagnosis: two rebuilds went into the
link type and the filesystem, neither of which was involved.

**Finder writes `.DS_Store` asynchronously, and losing that race ships an
unstyled image with no error at all** — `make dmg` succeeds, notarization
succeeds, and the DMG opens as a plain Finder window. It happened exactly that
way: one build was fine and the next silently had no `.DS_Store`, from
identical code. `make-dmg.sh` now waits for the file and then checks it
contains `backgroundImageAlias`, because the file appears the moment Finder
touches the window, before the backdrop is recorded. Never judge a disk image
by its exit code; mount it.

**A mounted volume with the image's name makes Finder style the wrong disk.**
The AppleScript names the disk, so with the last image of this version still
mounted — say, after mounting it to check — the new one attaches as
`<name> 1`, the layout goes to the old one, and the build fails after
notarization with the `.DS_Store` error above. `make-dmg.sh` refuses when
`/Volumes/<name>` exists — once the app is built, since its Info.plist names
the version, and before any notarization — and checks the mount point again
after attaching, because notarization leaves minutes in which to mount
something.

`Scripts/app-icon.swift` recentres the artwork before `iconutil`, because the
rock sits about 100px nearer the top of its own artboard than the bottom and
macOS 26 composites app icons onto a tile where that shows. Measure it against
the **backdrop colour, not alpha**: qlmanage composites onto opaque white, so
every pixel is alpha 255 and an alpha scan reports the full canvas as content —
a confident no-op crop.

Apple's timestamp service fails intermittently, and it fails late, after
notarization has already run. `Scripts/codesign-retry.sh` retries; both scripts
sign through it so their signatures cannot diverge.
