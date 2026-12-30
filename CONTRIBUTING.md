# Contributing

```sh
swift build --target TraciveSDK
swift test --filter TraciveSDKTests
```

Those two cover `TraciveSDK`. The extended products are iOS only: see
[The extended products](#the-extended-products).

macOS only. The package targets iOS 15 / macOS 12 and leans on CryptoKit, Security and the system
libsqlite3; none of that exists on a Linux runner, so there is no Linux job to keep green.

> **CI is off.** The workflow is set to manual dispatch only, to stop metered Actions minutes on a
> private repository — see the note at the top of `.github/workflows/ci.yml`, and re-enable it when
> there is budget. Everything below still describes real gates; the only change is that **nothing
> runs them for you**. Run the two commands above before you push, and read the rest of this file as instructions
> for a human rather than a description of a robot.

## Read the exit code, not the output

`swift test` prints `Executed N tests, with 0 failures` **once per suite**. A 250-test run emits
eleven such lines, and every one of them says "0 failures" about its own suite while the run as a
whole can still be red. Grepping for that string is how a broken build gets reported as passing —
it has happened here.

The last line is the total, and `$?` is the answer:

```sh
swift test --filter TraciveSDKTests; echo "exit: $?"
```

Read the total too. A filter that matches nothing executes 0 tests and still exits 0.

Do not reach for `${PIPESTATUS[0]}` to read it through a pipe. In zsh — the default shell on macOS,
where this package is developed — that array is spelled `pipestatus` and is 1-indexed, so
`${PIPESTATUS[0]}` expands to nothing. The line prints `exit:` with an empty value after it, which
at a glance reads exactly like success. Redirect to a file and read `$?` with no pipe at all.

The swift-testing runner also announces `Test run with 0 tests in 0 suites passed`. That is not a
warning: this package's tests are XCTest, so that runner legitimately has nothing to do.

---

## The extended products

`TraciveSDKExtended` and `TraciveSDKExtendedUI` depend on the `TraciveReportCore` binary, which has no
macOS slice. Their tests run on a simulator, and they compile to nothing in `swift test` on a Mac:

```sh
xcodebuild test -scheme TraciveSDK-Package -destination 'id=<simulator udid>' \
  -skipPackagePluginValidation
```

`Package.swift` takes the binary from one of two places, between its `swift-binary-target` markers:

- **A local path**, `Frameworks/TraciveReportCore.xcframework`, which is git-ignored. Build it in
  `tracive-sdk-kotlin` with `./gradlew :tracive-sdk-extended:assembleTraciveReportCoreReleaseXCFramework`
  and copy it there. Without that file nothing here builds, `TraciveSDK` included.
- **A release URL.** Every tag must carry this form, because a partner has no local file. A tag with
  the local path breaks every partner who resolves it, whichever products they use. The release
  workflow refuses to tag one: see [`Docs/RELEASING.md`](Docs/RELEASING.md).

```sh
swift package compute-checksum TraciveReportCore.xcframework.zip
Scripts/swift-binary-target.sh <url> <checksum>   # Scripts/swift-binary-target.sh --local goes back
```

Keep `#if os(iOS)` out of `Sources/TraciveSDKExtended*`: the Flutter and React Native pods copy those
files and must stay in sync. The test files are not copied, which is why the guard is there instead.

---

## What CI enforces, and why

Everything below runs on every push and pull request. None of it needs network access — a test that
reached a real host would fail whenever that environment is down or mid-deploy.

- **A Swift 6 toolchain is required, not preferred.** The language-mode gate passes
  `-swift-version 6`, which older toolchains reject. The job fails loudly on an old toolchain rather
  than skipping the gate, because a skipped gate reads exactly like a passing one.
- **Swift 6 language mode**, and **`-strict-concurrency=complete -warnings-as-errors`**. Data-race
  diagnostics are the point; a warning that nobody fails on is a warning nobody reads.
- **The package builds for iOS**, not only for the host. A macOS-only build will not tell you that
  an API is unavailable on the platform every integrator ships to.
- **The example app builds.** It consumes the SDK through a local path dependency, the way a
  partner consumes it, so a break in the public surface fails here before it fails for them.
- **No third-party dependencies**, in either manifest.

That last one is a design commitment, not tidiness: a partner integrating a fraud-check SDK takes on
its supply chain, and the `TraciveSDK` product hands them none.

The guard asserts against `swift package dump-package` rather than `Package.resolved`, and that
detail is load-bearing. The earlier version resolved the package and then inspected the lockfile
`if [ -f ... ]` — but a dependency-free manifest produces no lockfile, so the body never ran and the
step was unconditionally green. It also assumed the v2 lockfile format and covered only the root
manifest, leaving `Example/Package.swift` — which has a real `dependencies:` array — entirely
unchecked. `dump-package` always produces output, so there is no "file missing, therefore fine"
path. A local path dependency is allowed; every other kind fails the build.

---

## The grammar fixture is not yours to edit

`Tests/TraciveSDKTests/Fixtures/query-grammar-vectors.json` is vendored **byte-identically** into
four SDK repositories, and its expected values were produced by executing the server's own key
normalizer. If your implementation disagrees with a vector, your implementation is wrong.

A grammar change starts at the Tracive API and lands in all four SDKs together, or it drifts.

Its SHA-256 is pinned in `query-grammar-vectors.sha256` beside it, and two things read that one
file: `testTheFixtureMatchesItsPinnedContentHash`, so the fixture cannot move without `swift test`
going red on your own machine, and a `shasum -a 256 -c` step in CI. Neither of them looks at the
JSON's meaning, which is the point — every other test decodes the file and drives its vectors, so
reindenting it or reordering its keys used to change nothing anybody could see. An audit proved it
by reformatting the fixture from 21 662 bytes to 32 533 and watching all 259 tests stay green.

If the pin goes red, the fixture moved. Re-pinning is the wrong repair unless the new bytes came
from upstream and are landing in the other three repositories in the same breath.

The same holds for `report-package-vectors.json`, the format of the package `openReportForm` hands
to the Tracive app. It is pinned by `report-package-vectors.sha256` and driven by
`ReportPackageVectorTests`; the Kotlin SDK's copy is the canonical one.

### And nothing may sit between a fixture value and the assertion that reads it

Pinning the file is only half of it. The pin proves the *bytes* did not move; it says nothing about
whether a test still asserts what they mean. So: no exception map, no ternary on a "pending" or
"known-failing" lookup, no allow-list of vector ids, no filter applied to the vector list before it
is iterated. A fixture value goes straight into the assertion, and if a vector genuinely cannot be
satisfied, a red build is the correct outcome and the conversation belongs upstream.

This is written down because it happened in the React Native SDK, and nothing about it was React
Native-specific. A test there declared an empty map of "pending" guard cases and consulted it before
each expectation:

```ts
expect(isValidRecordKey(value)).toBe(pending ? PENDING_GUARD_CASES[value] : safe);
```

It was empty, so it changed no outcome — and that is exactly what made it worth removing. The
fixture stayed byte-identical, its hash check passed, the pinned vector counts still matched, and
every one of those guards would have stayed green while a single entry in that map let that SDK
disagree with the shared contract in silence. A mechanism whose only purpose is to opt out of the
anti-drift contract while staying green should not exist, empty or not.

No tool catches this, and none can: while that map was empty the behaviour was identical, so there
was nothing for a check to observe — and once it held an entry, the test would pass *because* of it.
It is on you and on the reviewer, at the moment the line is written.

---

## Foundation's defaults are not the specification

The server folds identifiers with JavaScript string semantics, so `QueryFolding.swift` reproduces
those semantics rather than Swift's. This is the part of the SDK most likely to look like it has
gratuitous hand-written character classes in it. It does not.

`trimmingCharacters(in: .whitespacesAndNewlines)`, `lowercased()`, `CharacterSet.decimalDigits` and
`String.isEmpty` all have reasonable Foundation definitions that differ from JavaScript's at the
edges — and the edges are where fraud identifiers live, because that is where a scammer puts them.
The fixture's `crossLanguageSemantics` section states the exact trim set, digit set, case mapping
and NFC scope the server uses. Follow it, and prefer a table you can diff against that section over
a platform call that is *nearly* right.

Never use `lowercased(with:)`, `uppercased(with:)` or any locale-sensitive comparison in folding
code. A Turkish locale silently changes what a key hashes to.

---

## Things that look like nits and are not

**Do not add an API key parameter anywhere, in either mode.** There is none, by design: a long-lived
secret shipped inside a mobile binary is a published secret. `OAuthTests` asserts that neither
`api_key` nor `apiKey` appears among the authorize parameter names, and `ClientTests` asserts the
same of the authorize URL's query string.

The `TraciveError.invalidApiKey` case is not a contradiction — it exists because the server can
answer `invalid_api_key`, and an error the SDK can receive still has to be representable. Mapping a
response is not sending one.

**Do not retry a check without an `Idempotency-Key`.** The SDK cannot tell whether the first attempt
was billed, so a blind retry risks charging a partner twice for one answer.

**Do not add a `domain()` query builder.** The Tracive API indexes six identifier types. A domain
key would match nothing — and a miss is still billed, so the cost of the mistake lands on the
integrator.

**Do not widen the `.serverFirst` fallback.** It degrades to the cache only when
`error.isTransient` — a network failure, 429 or 5xx. A 402 or 403 is a real answer about the
caller's account, and serving a cached verdict instead hides a billing or permission problem until
it becomes someone else's incident.

**Do not let `detail: .full` touch the cache, in either direction.** The stored projection keeps
`tags` and `disclaimer`, both localized, under a key that carries no locale — and full detail is the
only level that sends one. The gate is the safety property; the projection is not locale-proof.

**Never open a WebView**, and never add a method that would let a caller ask for one. App Links do
not fire from an embedded browser, and RFC 8252 §8.12 forbids it because the embedding app can read
the user's credentials. `AuthLauncher` has exactly one opening method for that reason.

---

---

## Differences from the sibling SDKs that are deliberate

Two separate audits have now raised these as findings. They are decisions, and this list exists so a
third does not spend its budget re-deriving them. Anything that differs across the four SDKs and is
**not** on this list is drift, and worth reporting.

- **There is no `close()` here, and Kotlin and Flutter have one.** Theirs release an HTTP connection
  pool that has to be let go of explicitly. SQLite closes on `deinit` and `URLSession` needs no
  shutdown of ours. A no-op `close()` here would teach a reader that calling it matters.

- **`cacheInitializationError` is Swift-only, and belongs here.** This is the only SDK that opens a
  default cache itself and degrades to `NoOpCheckCache` when it cannot, so it is the only one with a
  failure to report. Kotlin opens nothing (`DisabledCheckCache` until a host passes one), Flutter
  rethrows per operation, React Native surfaces a read fault as `cache_read_failed`. None of them
  swallows it.

- **`onAuthResult` and `startLinkListener` are React Native-only.** Android delivers the redirect as
  an intent and iOS as `onOpenURL`; React Native has neither, so its SDK owns the `Linking`
  subscription. Nothing to mirror here.

- **The client fronts consent in all four now.** `authorize`, `handleCallback`, `isAuthorized` and
  `clearCache` sit on the client everywhere, delegating to the OAuth flow. Kotlin gained them last;
  they were added rather than removed from the other three because the surface had already shipped
  to partners.

- **A 401 naming something other than the bearer still costs one refresh.** The rule is: the
  terminal codes surface, everything else refreshes once and replays. A hypothetical
  `invalid_api_key` would therefore spend a refresh — which buys nothing, and costs nothing either,
  because there is no API key in this SDK to be invalid and the second 401 surfaces. Narrowing the
  trigger to one exact code is the change that would actually hurt: a bare 401 from a gateway or a
  reverse proxy carries no code at all, and that is the case the rule exists for.

- **The spent-refresh-token history is not persisted.** It dies with the process, on purpose —
  `TraciveOAuth.spentRefreshTokens` says what that costs (one re-consent after a rolled-back store)
  and why paying it beats writing dead refresh tokens to disk forever.

- **The single-flight latch on checks covers different ground in each pair.** Kotlin and Swift keep
  the cache write inside the flight, so a collapsed check is stored once; Flutter and React Native
  latch the network call alone and let each caller write. The request count — the thing that is
  billed — is identical, and so is what a caller observes.
- **All four app-presence probes follow the environment, but Kotlin's asks a different question.**
  This package, Flutter and React Native probe the app's URL scheme — on iOS that is the only tool
  there is, since `canOpenURL` inspects a scheme and nothing else. Kotlin has real Android code, so
  it checks the exact application id through `PackageManager` and takes its package visibility from
  a `<queries><intent>` on the authorize App Link — a scheme any app may declare, an App Link only
  the build named in the host's assetlinks can. Kotlin is therefore the strictest of the four, and
  iOS cannot be brought up to it. This used to read "Kotlin's probe does not follow the
  environment", which was true, and was caused by a hygiene rule that has since been corrected.

- **The pending-authorization window is configurable everywhere except Swift.** Kotlin, Flutter and
  React Native all take it as a parameter, so an integration spanning more than one can set the same
  number in each; Swift refuses on purpose, so there is exactly one place its number lives. Kotlin's
  parameter is spelled `private val`, which privatises the generated property and not the parameter
  — an earlier version of this list read that as "not configurable", which Kotlin's own CHANGELOG
  contradicts.

## Tests

No unit test opens a socket, touches the Keychain of a real device, or launches a browser. Every
capability that reaches outside the process is a protocol; inject a fake.

When you add a test, check that it can fail. Set the value it asserts to something wrong and watch
it go red before you commit it. A test that passes against the bug it was written for is worse than
no test, because it also stops anyone else from writing a real one.

---

## The public-hygiene rule

**This repository is published.** Nothing in it — source, comments, documentation, test names, error
strings or commit messages — may name any of the following:

- an internal repository or an internal design document;
- a backend commit, source path or symbol;
- a server-side function name;
- the backend's database product, or any internal collection path;
- roadmap phase jargon in any language other than English.

Say **"the Tracive API"** or **"the server"**. Say **"record key"**. Say **"phase 1" / "phase 2"**.

Android application ids are exempt, production and sandbox alike, plus this repository's own GitHub
path. Withholding an application id protects nothing: each authorize host publishes its own, and its
signing-certificate fingerprints, at `/.well-known/assetlinks.json`, because that is what an App
Link association is. This rule used to ban the sandbox id on the grounds that naming one "only
discloses that it exists"; that reason was void from the day the sandbox App Link went live.

As it happens this package barely names them — it is an iOS SDK and probes a URL scheme — so the
exemption is here for consistency with the other three SDKs rather than because much needs it.

The repository's own path is carved out because the rule was over-broad, not because the repository
was in violation: `README.md` and `Docs/integration.md` open with
`.package(url: "https://github.com/pleistocent/tracive-sdk-swift.git", …)`, and the changelog's
compare links are built from the same path. That is the install instruction. A published package
that may not name the repository it is published from cannot be installed, and a rule that forbids
what the artefact necessarily ships teaches reviewers to ignore it. The React Native SDK's
`CONTRIBUTING.md` carries the same carve-out in the same words.

Nothing else about a repository is carved out. "This repository's own GitHub path" means this
package's public URL and nothing beyond it — not a private repository, not another Tracive
repository, and not a path with an internal branch, commit or file appended. The single exception is
the Kotlin SDK's `TraciveReportCore` download in `release.yml`, allowed as that exact URL.

`node Scripts/check-hygiene.js` scans for all of this, and CI runs it. It proves every one of its
rules can still fire — against its own self-test corpus — before it scans anything, and refuses to
run if one matches nothing: a check that cannot fail is worse than no check, because it reads as
coverage.

It arrived on 2 August 2026, after the author shipped 39 Indonesian-language fixture notes into
four published repositories. Only React Native had a scanner; it caught them, and the other three
took the same file without a word. The scan does not replace reading your diff as a stranger
would — it catches the class of mistake a tired reviewer waves through.
