# TraciveExample

A two-tab SwiftUI demonstration of the Tracive SDK: a scammer check, and reporting a scammer.

```bash
cd Example
swift build
```

CI builds this on every PR, which is the point: it is the only sample code in the repository that
cannot rot silently.

## What it shows

- Normalising a phone number to **E.164 before** building a `TraciveQuery` — the SDK rejects a
  local-format number, and this is where that has to be handled.
- The SDK's real encrypted cache in front of the check, so the same number twice returns
  `origin == .cache`.
- A verdict rendered as *advice*, not as a ruling, with `CheckResult.disclaimer` always visible.
- A **QRIS** switch on the same screen. One field takes a scanned payload, an NMID or a merchant
  PAN, and **Use the sandbox QR** fills in the sandbox's HIGH QRIS (`ID9900000000101`). When the
  QRIS owner has replied, `rightOfReply.text` sits right below the warning, as written. In the
  sandbox every organisation can check QRIS; in production it needs an agreement that covers QRIS,
  and without one the API answers `unsupportedInputType`.
- Provenance in the UI: a cached answer says so, and says how old it is.
- Every `TraciveError` mapped to something a user can act on — including the 402, handled by catching
  it rather than by calling `credits()` first.
- A **Report** tab: a mock transaction detail whose button calls `openReportForm` with the
  recipient's bank account, yesterday's date and a receipt generated in code (one PNG, one PDF). See
  [Reporting a scammer](#reporting-a-scammer).

## It runs entirely offline

The screen is wired to `SampleChecker` rather than to a client, so it needs neither credentials nor
a reachable host — which is what keeps it runnable on a fresh clone and in CI. It returns canned
verdicts keyed on the last digit of the number:

| Last digit | Result |
|---|---|
| `1` | `HIGH` — 23 reports, tags, linked accounts |
| `2` | `ELEVATED` |
| `3` | `CAUTION` (a QRIS also gets the owner's right of reply) |
| `9` | throws `insufficientCredits` (the 402 path) |
| anything else | `NONE`, `found == false` |

A QRIS keys on the last digit of its NMID or PAN the same way, and its hits carry `qris` details.
Check the same number twice and the second answer comes back from the cache.

## Wiring it to the real SDK

The screen depends on `ScammerChecking`, not on `TraciveClient`. Swapping in the real thing is one
type:

```swift
struct LiveChecker: ScammerChecking {
  let client: TraciveClient
  func check(_ query: TraciveQuery) async throws -> CheckResult {
    try await client.checkScammer(query)
  }
}

ScammerCheckView(checker: LiveChecker(client: tracive))
```

Use that same seam in your own app. It is what lets you unit-test what your UI does for `HIGH`, for a
402 and for a timeout — none of which you can reliably provoke against a real server, and all of which
are the cases that matter.

## Using it as your own experiment ground

Everything you have to supply, and every demo shortcut you have to take back
out, is marked `TODO(partner)`:

```bash
grep -rn "TODO(partner)" Example
```

## Running it as an app

This package stays a **library** so `swift build` can verify it on a Mac with no simulator and no
Xcode project involved. `App/` is an iOS app target that hosts the same views, so the example can
also be installed and run:

```bash
open App/TraciveSwiftExample.xcodeproj      # pick a scheme, then ⌘R
```

Or from a terminal:

```bash
xcodebuild -project App/TraciveSwiftExample.xcodeproj -scheme demo \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' build
```

### Three flavors, one scheme each

| Scheme | Talks to | Installs as |
|---|---|---|
| `demo` | nothing — `SampleChecker`, in-process | `id.tracive.sdk.sample.swift`, "Swift Demo" |
| `sandbox` | `https://api-sandbox.tracive.id/v1` | `….swift.sandbox`, "Swift Sandbox" |
| `production` | `https://api.tracive.id/v1` | `….swift.production`, "Tracive Swift" |

`demo` is the offline stub described above. `sandbox` and `production` are the real integration: a
`TraciveClient` for that environment behind the same screen (`LiveChecker`), with **Authorize**,
which runs the OAuth round trip through the Tracive app and back through `.onOpenURL`. Put the
client id Tracive issued you for each environment in `App/Sources/Flavor.swift`, and register that
flavor's redirect on it — they are separate registrations, and a sandbox client id is unknown to
production.

Each flavor installs as its own app. The SDK's token store and cache are not keyed by environment,
so one app rebuilt for another environment would send the old grant there and serve the old
verdicts as its answers. The demo keeps the original bundle id because that is where earlier
installs keep their cache of canned verdicts.

The per-flavor values — bundle id, display name, redirect scheme — live in `App/Flavors/*.xcconfig`,
and `Info.plist` hands the flavor and the redirect to `Flavor.swift`. The redirects are private-use
schemes (`tracive-swift-sandbox://oauth/callback`) only because this example controls no domain; a
real integration uses a Universal Link it owns — see [`../Docs/integration.md`](../Docs/integration.md).

Every flavor wears the Tracive icon with a red `SDK` ribbon so it is not mistaken for the real
Tracive app on a device that has both.

The project is generated from [`App/project.yml`](App/project.yml) by
[XcodeGen](https://github.com/yonaskolb/XcodeGen) and committed so the repository can be opened
without installing anything. Change the spec, not the `.pbxproj`:

```bash
brew install xcodegen && cd App && xcodegen generate
```

### Reporting a scammer

The **Report** tab works in every flavor, the demo included: `openReportForm` needs no sign-in, no
network and no credit, so there is nothing to stub. The screen depends on `ReportFormOpening`; the
app's `LiveReportFormOpener` is the one-line call, anchored with `.keyWindow` because SwiftUI has no
`UIView` to hand.

The segmented picker chooses which Tracive build receives the report, and defaults to **Sandbox**:

| Picker | Hands over to | Schemes probed |
|---|---|---|
| Sandbox | `com.pleistocent.tracive.sandbox` | `tracivesandbox-report`, then `tracivesandbox` |
| Production | `com.pleistocent.tracive` | `tracive-report`, then `tracive` |
| Dev build (QA) | `com.pleistocent.tracive.dev` | `tracivedev-report`, then `tracivedev` |

The picker passes an explicit `target:`. A real integration leaves it out and lets the client's
`environment` decide; the dev build is Tracive's internal QA build and is reachable only this way.

To try it against the sandbox app: install the Tracive sandbox build on the simulator, run any
scheme, open **Report**, keep **Sandbox** and tap **Report this account**. Pick the Tracive icon in
the sheet, and the screen reads "Opened in Tracive with the account, the date and both receipts".
Choose **Dev build (QA)** instead to hand the report to a locally built dev app. A Tracive build
that predates report packages gets the account only, through a link; with no Tracive build at all,
the install page opens.

### What the app exercises that `swift build` cannot

`ScammerCheckView()` builds its own in-memory cache with an ephemeral key, which is right for a
library CI compiles and never runs. `App/Sources/TraciveExampleApp.swift` instead passes a cache
backed by the on-disk `SQLiteCheckCache` and `KeychainCacheKeyStore`, because that pairing needs an
app sandbox and a Keychain to exist at all. Check a number, relaunch, check it again: a **Cached**
badge after a cold start is the data key surviving the process.

That same composition root is where the live flavors inject a real `TraciveClient` — the app passes
a `ScammerChecking`, so pointing this screen at a live environment is one type, not an edit to the
UI. The demo stays the stub: an example that needs credentials and a reachable host is one nobody can
run on a fresh clone.

For a real integration you also need `LSApplicationQueriesSchemes` containing `tracive`,
`tracivesandbox`, `tracive-report` and `tracivesandbox-report` (the app's `Info.plist` has those,
plus the dev build's pair for the Report tab's QA option) and a Universal Link redirect URI — see
[`../Docs/integration.md`](../Docs/integration.md).
