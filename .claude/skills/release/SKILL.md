---
name: release
description: "How this app's distributable disk image is built and checked: Developer ID signing, notarizing and stapling both the app and the DMG, what make dmg and make release each refuse, re-checking Gatekeeper against a quarantined copy, the signing identity and team IDs, storing the notary credentials again, and getting a new Developer ID certificate. Use when building a DMG, cutting a release, or when signing, notarization or Gatekeeper fails."
---

# Distribution — current state

**Solved.** `make dmg` produces a Developer ID signed, notarized, stapled disk
image that opens on any Apple silicon Mac with no warning. It does not open on
an Intel Mac at all: `swift build -c release` builds for the host only, so the
binary is arm64 (`lipo -archs` to check). `--arch arm64 --arch x86_64` builds a
universal one, though Xcode 27 warns that x86_64 is deprecated, and macOS 26
is the last release Intel Macs get. Verified against a *quarantined*
copy, not just a local one — `spctl` on a file you built yourself proves very
little, because the flag Gatekeeper keys off is only set on download. To
re-check after changes:

```sh
xattr -w com.apple.quarantine "0083;0;Safari;" /tmp/copy.dmg
spctl --assess --type open --context context:primary-signature -vv /tmp/copy.dmg
```

Identity: `Developer ID Application: Christopher Bunting (2LKH737S2W)`, G2
sub-CA, expires Aug 2031. Notary credentials live in the keychain under the
profile `menu-bar-frequencies-forever`; override with `NOTARY_PROFILE`. On a
new machine, or after an Apple ID password change revokes app-specific
passwords, store them again with:

```sh
xcrun notarytool store-credentials "menu-bar-frequencies-forever" \
    --apple-id <your-apple-id> --team-id 2LKH737S2W \
    --password <app-specific-password>   # appleid.apple.com > Sign-In and Security
```

`make dmg` prints this itself when the certificate is present and the
credentials are not, so the instruction arrives when it is needed.

`build-app.sh` signs with the Developer ID identity whenever the keychain holds
one — hardened runtime and secure timestamp included, because notarization
rejects a build without them and by then the signature is set — and drops to
ad-hoc otherwise. `make dmg` then notarizes and staples the app, builds the
image, notarizes and staples that too, and verifies with `stapler validate` and
`spctl`. Two Apple-side facts to keep in mind:

- **Stapling the app matters separately from stapling the DMG.** Notarize only
  the image and the copy dragged into `/Applications` carries no ticket, so it
  needs Apple's server to vouch for it and fails on an offline Mac.
- **A Developer ID signature without notarization is rejected exactly like an
  ad-hoc one**, so there is no useful half-way build. `make dmg` checks for
  notary credentials *before* the slow part and stops if they are missing.

`make dmg` still builds ad-hoc when there is no certificate, for local
testing. `make release` does not: it sets `REQUIRE_DISTRIBUTABLE`, so an
ad-hoc build stops with an error instead of ending in a correctly named DMG,
exit 0 and a note — which is what it did until 2026-09. It also refuses a tree
with uncommitted changes, because SwiftPM compiles every source file in this
iCloud-synced folder, committed or not. The version stamp is the one exception:
release writes it, and a re-run after a failed notarization must not trip over
it.

Getting the certificate, if it ever has to be done again:

- **Developer ID Application, not Installer.** They sit next to each other in
  the portal and *Installer* signs `.pkg`s, which this project does not ship.
  That mistake was made once and costs a full round trip.
- **Keychain Access's Certificate Assistant fails** here with "The specified
  item could not be found in the keychain", and the keychain config is fine —
  login is default, unlocked, in the search list. Generate the CSR with
  `openssl req -new -newkey rsa:2048 -nodes` instead and import the key with
  `security import … -T /usr/bin/codesign`, which also spares you the signing
  prompt later. One CSR can be submitted for several certificate types.
- Two team IDs are in play: `2LKH737S2W` (the paid membership, Developer ID and
  Apple Distribution) and `D2G3X47LT7` (Apple Development).
- The App Store Connect keys in `~/.appstoreconnect/private_keys/` both return
  **401** to `notarytool history` — team keys needing `--issuer`, or lacking
  the role. An app-specific password is the simpler route.

How `make-dmg.sh` styles the disk image window, and how that has failed, is in
`.claude/rules/disk-image.md`.
