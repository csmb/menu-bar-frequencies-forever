---
paths:
  - "Sources/BFFCore/BFFAPI.swift"
  - "Sources/BFFCore/NowPlaying*.swift"
  - "Sources/BFFCore/ShowDirectory.swift"
  - "Sources/BFFCore/MusicLinks.swift"
  - "Sources/BFFCore/StationLinks.swift"
  - "Sources/BFFCore/Artwork.swift"
  - "Sources/BFFCore/PlayerController.swift"
  - "Sources/BFFCore/AppModel.swift"
  - "Scripts/Info.plist"
  - "Tests/BFFCoreTests/NowPlaying*Tests.swift"
  - "Tests/BFFCoreTests/ShowDirectoryTests.swift"
  - "Tests/BFFCoreTests/MusicLinksTests.swift"
  - "Tests/BFFCoreTests/ArtworkTests.swift"
  - "Tests/BFFCoreTests/UserAgentTests.swift"
  - "Tests/BFFCoreTests/ReconnectTests.swift"
  - "Tests/BFFCoreTests/LiveReconnectMeasurement.swift"
---

# BFF.fm's APIs

Developer rules: <https://developer.bff.fm/about/developer-rules>. They ask for
`app_id` in **reverse URI form** — hence `com.bunting.menu-bar-frequencies-forever`, not a
slug — and to poll gently. Metadata is fetched once every 30s, backing off
toward 8 minutes while their info service fails, and only while playing or
while the dropdown is open. All identity and URLs live in `BFFAPI.swift` so
they cannot drift apart.

Every request to their data carries the User-Agent and `app_id`, artwork
included: cover art is loaded by `Artwork`, through the same live provider as
now.json. Until 2026-09 it went out through SwiftUI's `AsyncImage`, which can
set neither — so the request made most often was the one they could not
attribute. Show pages, being the website rather than an endpoint, get the
User-Agent only.

The User-Agent's version is the app's, read at runtime from the bundle's
Info.plist — the file `make release` stamps — so a release moves it with
everything else. Set by hand, it still said 1.0 in 1.4. Outside the app bundle
(`swift test`, a bare `swift run`) it says `dev`, because the main bundle there
is some other program's. A test builds a bundle from the real
`Scripts/Info.plist`, so the bundle identifier and `appID` cannot drift apart
— which would quietly send `dev` from the shipped app — without it failing.

| What | Where |
|---|---|
| Now playing | `data.bff.fm/api/data/onair/now.json` — all fields optional |
| Stream | `stream.bff.fm/1/mp3.mp3` → **302** to an Icecast CDN; `app_id` is dropped at the redirect |
| Schedule | `data.bff.fm/shows/all.ics` — the only place show names are paired with URLs |

`data.bff.fm/api/data/tracks/now.json` returns `{}`. Ignore it.

## Being a good guest

The station gets nothing from us but load, so the app is built not to cost them
more than it must. Two rules hold this up, and each has been broken twice:

- **Every URL we did not write goes through `BFFAPI.trusted`.** The schedule
  feed's `URL:` property, the `image`/`program_image` fields, and the
  `/people/` hrefs scraped from a show page are all data, and each ends up
  either fetched by us or opened in the user's browser. Unchecked, anything
  able to alter one of those responses could point every installed copy of this
  app at a URL of its choosing. `trusted` requires https and a `bff.fm` host —
  `hasSuffix(".bff.fm")` plus an exact match, because a bare suffix test
  accepts `notbff.fm`. The host must first be a plain DNS name, `[a-z0-9.-]`
  only, because the suffix test is only as good as the string it runs on:
  `https://[::ffff:203.0.113.7%25x.bff.fm]/` is an IPv6 address whose zone ID
  ends in `.bff.fm`, and the network stack ignores the zone and connects to
  the address. That one passed the check until 2026-09. Credentials in the URL
  are refused too.
- **A user cannot outpace the poll interval by clicking.** Opening the dropdown
  starts polling and polling starts with a fetch, so every click on the menu
  bar icon was a request — a dozen idle open/closes sent a dozen, against a
  documented one per 30s. `NowPlayingService` stamps `lastRequested`
  **synchronously in `fetchNow()`**, not inside the async `fetch()`: stamped in
  the Task, a burst of clicks all read the old value before the first one
  recorded anything, and the throttle looked right while doing nothing. The
  schedule feed has its own `retryFloor` for the same reason, and so does each
  DJ's show-page lookup — which went without one until 2026-09, so a dozen
  opens against a failing show page sent a dozen requests.

A third rule joined them with auto-reconnect: **a drop costs at most five
reconnect attempts**, each of them two connections — AVFoundation opens a probe
and then the stream. The backoff runs 2→32s and then settles into `.failed`
rather than retrying forever; reconnect arms only after playback actually
started, so Play against a down stream still fails within one watchdog. The
budget is per drop, not per press of Play: once playback has held for a minute
(`steadyAfter`) the incident is over and the next drop gets its own retries.
It is never reset on reaching `.playing` alone, which would let a stream that
connects and drops straight away cycle forever. Wake from sleep restarts with
a fresh budget because the network story genuinely changed — but it is not a
press of Play. Whether playback had started survives the sleep, so the rebuild
right after a wake, which is the one most likely to fail while Wi-Fi rejoins,
backs off instead of giving up. Routing wake through `play()` once cleared that
and made the first post-wake failure final. Don't "improve" any of this into an
unbounded retry loop.

`MusicLinks.slug` is safe by construction — it splits on
`CharacterSet.alphanumerics.inverted` and joins what survives, so a slug holds
only letters, marks and digits and nothing that can end a path segment. That
means Unicode ones too, not `[a-z0-9]` as CLAUDE.md once claimed: `Røyksopp`
keeps its `ø` and `坂本龍一` stays as written. They reach the URL as
percent-encoded UTF-8, every byte of which is 0x80 or above, so no track title
can reach outside the path it is interpolated into. Do not "improve" it into
something that preserves punctuation.

The app writes one thing of its own to disk: `streamVolume`, its playback
level. Nothing of BFF.fm's is stored — no metadata, no schedule, no artwork
kept by us — so what was said to the station still holds. `defaults read
com.bunting.menu-bar-frequencies-forever` shows two more keys, both written by
Apple's frameworks rather than us: `AVRoutingControllerIRSessionServiceTokenKey`
(the AirPlay picker) and `NSStatusItem Preferred Position Item-0` (AppKit, where
the icon sits). A Mac that ran 1.4 or earlier may also hold
`NSWindow Frame com_apple_SwiftUI_Settings_window`: AppKit's record of the
empty Settings window dca63c1 removed, which nothing writes any more. If it
grows beyond those, check whether the new key is theirs before shipping it.
The stream's CDN also sets a one-hour `DASSessionId` cookie, which AVFoundation
keeps in the app's `~/Library/HTTPStorages` jar — framework-managed, like the
HTTP cache below.

Responses do land in `URLSession`'s shared HTTP cache, which is not ours and
obeys their headers: `no-cache, must-revalidate` on the API, `immutable` on
artwork. Leave it alone — turning it off would re-download 185KB covers
repeatedly, which is worse for them, not better.

## Link slugs — the important part

**Music slugs are derivable** (`MusicLinks.swift`): fold accents, lowercase,
drop `the`/`a`/`and`, run the words together. `The Color of Rain` →
`colorofrain`. Checked against 61 name/slug pairs from bff.fm's own markup.

**Show slugs are not.** The schedule feed pairs `Weird Al Jazeera` with
`/shows/a-hairy-home-companion` and `Bitch Talk Podcast` with
`/shows/bitch-talk`. `ShowDirectory` reads `all.ics` once per launch. Show
names go through iCalendar's TEXT unescaping (`\,` `\;` `\\` `\n`): the feed's
generator escapes commas — its own header reads `Best Frequencies\, Inc` — so
a show named with a comma or semicolon arrives escaped, and until 2026-09
never matched now.json's plain name. No current show has one.

**DJ slugs are not, and guessing them fails silently.** bff.fm answers an
unknown `/people/<slug>` with **HTTP 200** and its generic page — a derived
link looks like it worked and goes somewhere wrong. `Space Abuela` is
`/people/erikadelgato`; `Donna Arkee` is `/people/donna`, while
`/people/donnaarkee` is the decoy. `ShowDirectory` reads the show's page and
matches the presenter by name instead — by the name as it reads, after the
page's character references are decoded. bff.fm writes every apostrophe as
`&#039;`; decoding only `&#39;` left each DJ with one in their name unlinked.

Soft-404 signature when checking any bff.fm URL: ~4.3KB and a
`Dead Air - Best Frequencies Forever` title. A real page is 40KB+ and titled
after its subject. **Status code alone proves nothing.**
