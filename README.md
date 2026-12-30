# Tracive SDK for Swift

Scammer lookup for iOS apps — check a phone number, email, bank account, IBAN, crypto address,
social handle or QRIS against Tracive's community fraud index, with a local encrypted cache so the
same identifier is not billed twice.

**Version 0.4.0 · iOS 15+ / macOS 12+ · Apache-2.0**

---

## Read this before you plan an integration

Three facts, up front, because each of them changes what you can build this quarter.

### 1. Sandbox and production are separate registrations

Both environments answer — `https://api-sandbox.tracive.id/v1` and `https://api.tracive.id/v1`,
with consent in the matching build of the Tracive app — and each needs a client id issued for it,
with your redirect registered on that client. A sandbox client id is unknown to production. Build
against `.sandbox`; `.production` is the default.

Every test in this package still runs against an **injected fake transport**, not a server, and no
test in this repository is allowed to require one.

### 2. phase 1 is OAuth mode only

`TraciveMode.oauth` is the whole of the supported surface. `TraciveMode.proxy` — routing checks
through the partner's own backend — is **phase 2**. The type exists today so that adding it later is
not a source-breaking change for you, but every call made in Proxy mode throws:

```
TraciveError.notImplemented("Proxy mode arrives in phase 2")
```

That is deliberate and documented, not an unfinished stub. See `Docs/proxy-contract.md` for the
shape it will take, so you can design around it now.

### 3. There is no API key. Anywhere. In either mode.

There is no `apiKey` parameter in any public type in this package, and there will not be one. A
mobile binary cannot keep a secret: an API key compiled into an app is a published credential, and
publishing a credential that spends money is how a fraud-check integration turns into someone else's
billing incident.

Instead:

- **OAuth mode** carries a short-lived, user-scoped access token obtained through the Tracive app.
- **Proxy mode** (phase 2) carries whatever headers *your* backend mints for *your* gateway. Your
  server holds any Tracive credential; the app never sees it.

If a design document, a ticket or a helpful autocomplete ever suggests adding a key parameter here,
that is the bug.

---

## Zero third-party dependencies, by design

`Package.swift` has **no `dependencies:` array**, and CI fails the build if a third-party
dependency is ever declared — in this package or in the Example. The optional extended products are
the one exception to what follows: see [`Docs/extended.md`](Docs/extended.md).

This is a feature, not an accident of scope. When you add a fraud-check SDK you inherit its supply
chain: every transitive package is another maintainer who can ship code into your app, another
licence to clear, and another entry in your SBOM. Everything this SDK needs is already on the
device:

| Need | What it uses |
|---|---|
| HTTP | `URLSession` (Foundation) |
| JSON | `Codable` (Foundation) |
| SHA-256, AES-GCM, HKDF, P-256 | CryptoKit |
| Local storage | the system `libsqlite3` (`import SQLite3`) |
| Data-key storage | Security / Keychain, Secure Enclave-backed where available |

Notably there is **no SQLCipher**. The Swift cache encrypts each row's payload with AES-GCM instead
of encrypting the database file — same protection for the data that matters, no dependency. See
`Docs/caching.md` for why that trade is the right way round.

---

## Install

Swift Package Manager:

```swift
.package(url: "https://github.com/pleistocent/tracive-sdk-swift.git", from: "0.4.0")
```

then add `TraciveSDK` to your target's dependencies. In Xcode: **File → Add Package Dependencies…**

---

## Quick start

```swift
import TraciveSDK

let client = TraciveClient(
  mode: .oauth(
    // TODO(partner): the client id you were issued at registration.
    clientId: "your-client-id",
    // TODO(partner): a Universal Link on a host you own — an `applinks:` entitlement plus an
    // apple-app-site-association file on that host. Register it with Tracive too.
    redirectUri: URL(string: "https://yourapp.example.com/oauth/tracive")!,
    // TODO(partner): the narrowest set you need. Constants, not strings: the server rejects
    // the whole consent request when it does not recognise a scope name.
    scopes: [TraciveScopes.scammerCheck, TraciveScopes.creditsRead],
    // TODO(partner): your own stable, opaque id for this user. Required and never blank —
    // never a raw phone number or an email.
    partnerUserId: "your-user-id"
  ),
  environment: .production
)

// 1. Consent, once per user.
switch await client.authorize() {
case .authorized(let grantedScopes):
  break
case .appNotInstalled:
  // The SDK has already opened the install link — https://tracive.chottu.link/install,
  // carrying no OAuth parameters. Ask the user to come back and retry; there is no
  // deferred resume.
  return
case .denied:
  return
case .codeReceived(let code, let codeVerifier, let redirectUri):
  // TODO(partner): confidential clients only — send these over TLS to your own backend,
  // which completes the exchange with the client secret. Nowhere else.
  return
case .failed(let error):
  throw error
}

// 2. Build a query. Validation and folding happen here, before any network call.
let query = try TraciveQuery.phone(e164: "+6281234567891")

// 3. Check.
let result = try await client.checkScammer(query)

if result.found, result.riskTier == .high {
  showWarning(
    reports: result.reportTotal,
    tags: result.tags,
    disclaimer: result.disclaimer   // see "Surface the disclaimer" below
  )
}
```

A working, compiling SwiftUI example lives in [`Example/`](Example/) — it renders a result, honours
the disclaimer, and runs entirely offline against an injected checker, which is exactly how you
should unit-test your own integration.

### Scopes

`TraciveScopes` holds the wire strings. Use it instead of typing them:

| Constant | Wire value | Grants |
|---|---|---|
| `TraciveScopes.scammerCheck` | `scammer.check` | running a scammer check |
| `TraciveScopes.creditsRead` | `credits.read` | reading the user's remaining credits |
| `TraciveScopes.profileRead` | `profile.read` | reading the minimal user profile |

Ask for the narrowest set that works — every extra scope is one more permission on the consent
screen. And note where a mistyped scope surfaces: the authorization server is the only thing that
validates a scope name, and it rejects the **entire** consent request when it does not recognise
one. A typo is not a smaller grant, it is an integration that cannot authorize at all, and nothing
local will tell you.

---

## How it works

`TraciveClient` is the only type most integrations touch. It owns four collaborators: the query
builder that validates and folds an identifier before anything leaves the device, the encrypted
local cache, the OAuth driver, and the HTTP transport that every byte of traffic goes through.

```mermaid
flowchart LR
  APP["Your iOS app"] --> C["TraciveClient"]
  C --> Q["TraciveQuery"]
  C --> K["CheckCache"]
  C --> O["TraciveOAuth"]
  C --> T["HTTPTransport"]
  O -->|"Universal Link, no WebView"| TA["Tracive app"]
  T -->|"Bearer access token"| API["Tracive API"]
  TA -->|"consent and token issue"| API
  C -.->|"Proxy mode, phase 2"| BE["Your own backend"]
  BE -.-> API
```

Consent is an app-to-app handoff: the SDK checks that Tracive is installed, then opens the authorize
URL as a Universal Link that the Tracive app claims, and the redirect comes back to your app. A
check is validated locally, answered from the cache when it can be, and only then sent to the
server.

The full diagram set — the consent sequence, the single-flight token refresh, the cache routing
rules, and the folding grammar per identifier type — is in
**[`Docs/architecture.md`](Docs/architecture.md)**.

---

## Queries

Seven builders. Each one folds the input into the canonical `searchQueryIndex` that the server keys
on, and each one throws `TraciveQueryError` if the input cannot produce a key that could ever hit.

```swift
try TraciveQuery.phone(e164: "+6281234567891")
try TraciveQuery.email(value: "budi@example.com")
try TraciveQuery.bankAccount(countryAlpha3: "IDN", bankCode: "BCA", account: "3242424242")
try TraciveQuery.iban(iban: "DE89 3704 0044 0532 0130 00")
try TraciveQuery.crypto(chain: "ETH", address: "0x52908400098527886e0f7030069857d2e4169ee7")
try TraciveQuery.username(platform: "INSTAGRAM", handle: "@scammerx")
try TraciveQuery.qris(payload: scannedPayload)  // see QRIS below
```

`query.kind` says which type a query is. It is an open struct (`.phone`, `.email`, `.bank`,
`.crypto`, `.username`, `.qris`), not an enum, so a type the API adds later breaks nothing: a
`switch` over it keeps a `default:`.

`bankAccount` also takes the bank the way your own records may already name it — the national bank
code or the BIC:

```swift
try TraciveQuery.bankAccount(countryAlpha3: "IDN", bankShortCode: "014", account: "3242424242")
try TraciveQuery.bankAccount(countryAlpha3: "IDN", bic: "CENAIDJA", account: "3242424242")
```

Both are translated to Tracive's `bankCode` through a table that ships inside the SDK, offline, so
each builds exactly the key `bankCode: "BCA"` builds and shares its cache entries. Leading zeros are
optional (`14` finds `014`), and an 11-character BIC is looked up by its first 8. A code the table
does not list for that country throws `.unknownBankCode` before any request, so it is never billed.

**Validation is a cost control, not just hygiene.** A miss is billed the same as a hit, so a key that
cannot possibly hit — a local-format phone number, an alpha-2 country code, an empty account, a
value with no `@` passed to `email` — is a credit spent on nothing. The builders reject those
locally, before the request is made.

The email check is `@`-presence and nothing more. The server does not validate the shape of an
email, so `EMAIL_budi` is a legal key: it is looked up, it misses, and you are charged. But a
stricter address grammar here would be a downgrade, not an upgrade — rejecting an address the server
would have matched loses you a real fraud answer, which costs more than one miss. `budi@localhost`,
`budi@[192.168.0.1]` and `"budi something"@example.com` all build a key.

### QRIS

In production, only for an organisation whose Tracive agreement covers QRIS. For any other, the
check throws `TraciveError.unsupportedInputType` before anything is charged. In the sandbox every
organisation can try it on the test accounts.

```swift
// The text your QR scanner returned for the code the user is about to pay.
let query = try TraciveQuery.qris(payload: scannedPayload)
// Or what the user typed: the NMID on the merchant's sticker, or the PAN from a receipt.
try TraciveQuery.qris(nmid: "ID1020000000033")
try TraciveQuery.qris(pan: "936009143100000003")

let result = try await client.checkScammer(query)
showWarningBeforePayment(result)  // never block or hold the payment on it
if let reply = result.rightOfReply {
  showBelowTheWarning(reply.text)  // as written, untranslated
}
```

- **A warning, never a block.** Show the result before the user pays. Never block, hold or cancel a
  payment on it automatically; the `disclaimer` on a QRIS check says so too.
- **The owner's right of reply goes below the warning**, never above it, and exactly as written:
  do not translate or shorten `rightOfReply.text`. Its `language` is a BCP-47 code.
- **`result.qris`** carries what Tracive read from the reported QR: `merchantName`, `city`,
  `criteria` and `acquirer`. The merchant name is whatever the QR's maker typed, so never identify
  anyone by it. The PAN never comes back.
- **The payload is checked before any request.** A payload whose CRC fails throws
  `.qrisCrcMismatch` (the QR was edited or misread: tell the user it is not intact rather than
  calling it unreported). One with no NMID throws `.qrisNoNmid`. One from a medium or large
  business (UME, UBE) throws `.qrisNotIndexed`, because only micro and small businesses (UMI, UKE)
  are ever in Tracive's reports and the check could only be a billed miss. Anything else that is
  not a QRIS throws `.notAQris`. Static and dynamic QRIS are both accepted.
- **A PAN is two cache entries away from its NMID.** The server maps a PAN to its NMID after the
  charge, and a PAN it has never seen is a billed miss. The local cache keys on what you sent, so
  the same merchant checked by PAN and then by NMID is two entries, and the second check is billed.

### Local phone formats: `normalizePhoneNumber`

`phone(e164:)` takes E.164 and nothing else, so `081234567891` is refused rather than guessed at —
the SDK cannot know your dial code, and a wrong guess still costs a credit. `normalizePhoneNumber`
supplies the dial code, so you can accept numbers the way people in each country actually write them:

```swift
// Indonesians share numbers starting 08. Both produce PHONE_+6285718609079.
try TraciveQuery.phone(e164: try normalizePhoneNumber("IDN", "0857-1860-9079"))
try TraciveQuery.phone(e164: try normalizePhoneNumber("+62", "0857 1860 9079"))

// Or with the enum, when the country is known at compile time.
try TraciveQuery.phone(e164: try normalizePhoneNumber(.idn, "0857 1860 9079"))
```

The first argument is either an **ISO 3166-1 alpha-3** code (`IDN`, `USA` — case-insensitive) or a
dial code with or without `+` (`+62`, `62`). They are told apart by shape: letters mean alpha-3,
digits mean a dial code. Alpha-2 (`ID`) is refused, because this SDK speaks alpha-3 everywhere.

It is a free function, not something hidden inside `phone()`, because you need the E.164 form for
your own records, logging and outbound messaging too.

| Input | Country | Result |
|---|---|---|
| `0857-1860-9079` | `IDN` | `+6285718609079` — trunk prefix `0` dropped |
| `0062857 1860 9079` | `IDN` | `+6285718609079` — international prefix `00` dropped |
| `+62 857 1860 9079` | `IDN` | `+6285718609079` — already international, not doubled |
| `1 555 123 4567` | `USA` | `+15551234567` — NANP trunk prefix `1` dropped |
| `8 912 345 67 89` | `RUS` | `+79123456789` — Russian trunk prefix `8` dropped |
| `06 1234 5678` | `ITA` | `+390612345678` — Italy's leading `0` **kept**; it is part of the number |
| `+64 857 1860 9079` | `IDN` | **throws `.countryConflict`** — the `+64` contradicts `IDN` |
| `+0062 857 1860 9079` | `IDN` | **throws `.countryConflict`** — `+` and `00` do not stack |

Those last two rows are the rules these SDKs do *not* share with the Tracive app, and they differ
in kind. The first is safe: every input it rejects produced an unusable key in the app too. The
second is not — the app accepts `+00<dial>` and folds it correctly, so here the SDK is genuinely
stricter. `+` and `00` are alternative spellings of the same thing rather than stackable ones: what
follows `+` must be a country code, and `00` is none. The stored key is `PHONE_+<dial><number>`, and
admitting one malformed concatenation has no principled stopping point (`+000062`, `++62`).

`Country` is an enum of 245 cases with `dialCode`, `alpha2`, `alpha3` and `countryName`, and
`Country.fromAlpha3("idn")` looks one up case-insensitively.

Everything else here is a deliberate copy of the app's normalizer, pinned by
`phone-normalization-vectors.json` — vendored byte-identically into all four SDK repositories, like
the grammar fixture. If the app folded a number one way and this SDK another, one person would
become two record keys, and a report filed in the app would be invisible to a check made here.

**There is no `domain()` builder.** The plan lists a DOMAIN input type; the backend never shipped it
and emits only PHONE / EMAIL / BANK / CRYPTO / USERNAME / QRIS. A `DOMAIN_…` key would miss every
time, and you would be charged for every one of those misses.

The exact folding rules are pinned by `Tests/TraciveSDKTests/Fixtures/query-grammar-vectors.json`,
vendored verbatim into the Kotlin, Flutter, Swift and React Native SDKs. All four run it as a test,
so a fold that drifts in one language fails its own build rather than quietly building keys that
miss.

---

## Report a scammer

From a transaction detail screen, one call opens the Tracive app's report form with the scammer's
account, the transaction date and the receipt already filled in. It needs no `authorize()`, no
token, no network and no credit, so it works for a `.confidential` client too. Nothing leaves the
phone until the user submits the report inside Tracive.

```swift
let query = try TraciveQuery.bankAccount(countryAlpha3: "IDN", bankCode: "BCA", account: "1234567890")

let result = await client.openReportForm(
  query,
  incidentDate: ReportIncidentDate(transaction.date),   // the device's local day of that instant
  attachments: [
    .image(receiptPNG, mimeType: "image/png"),
    .pdf(receiptPDF),
  ],
  from: .view(reportButton)    // SwiftUI, or no view to hand: .keyWindow
)

switch result {
case .opened(attachmentsDelivered: true):
  break                        // the whole report reached Tracive
case .opened(attachmentsDelivered: false):
  showMessage("Tracive opened. Please attach the receipt there.")
case .cancelled:
  break                        // the user closed the sheet or picked another app
case .installPageOpened:
  showMessage("Install Tracive, then tap Report again.")
case .failed(let error):
  showMessage(error.localizedDescription)    // error.code: INCIDENT_DATE_IN_FUTURE, PDF_TOO_LARGE, …
}
```

On a device with a current Tracive app, iOS shows its "Open in" sheet (a popover on iPad, pointing at
the anchor) and the call returns once the user picks. Picking Tracive is the only choice that answers
`.opened(attachmentsDelivered: true)`. An older Tracive app gets the identifier through a link,
after iOS asks the user to confirm. With no Tracive app the SDK opens the install page, which carries
nothing from the report.

**Add both report schemes to `LSApplicationQueriesSchemes`**, next to the two you already have:

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>tracive</string>
  <string>tracivesandbox</string>
  <string>tracive-report</string>
  <string>tracivesandbox-report</string>
</array>
```

Only app versions that accept a report package register `tracive-report`. If your `Info.plist` lacks
it, `canOpenURL` answers `false` and every user gets the identifier-only link instead of the package:
nothing breaks, but the receipt never arrives. Sandbox and production each have their own build,
scheme and file type, so a sandbox client hands reports only to the sandbox app.

To let the user report without leaving your app, add the `TraciveSDKExtended` product, or
`TraciveSDKExtendedUI` for Tracive's screens. They are separate products because their binary adds a
14 MB framework, and they are iOS only. See [`Docs/extended.md`](Docs/extended.md).

Limits, checked before anything opens (the Tracive app checks them again):

| | |
|---|---|
| Types | JPEG, PNG, WebP, HEIC, HEIF, BMP, PDF. GIF is refused. The bytes must match the declared type |
| Count | 5, or 10 when the query is a phone number |
| PDF size | under 1 MiB (1,048,576 bytes) |
| Whole package | 20 MiB once encoded, roughly 15 MB of files |
| Date | not after the device's local today |

`ReportIncidentDate` is a calendar date with no time zone: build it from a `Date` (the device's local
day), from `year:month:day:`, or from a `YYYY-MM-DD` string. Only the last two can fail, and they
return `nil` rather than an invalid date.

To try it against a Tracive build the SDK does not know about, such as an internal QA build, pass
`target: ReportFormTarget(bundleIdentifier:scheme:capabilityScheme:fileExtension:)` and list that
build's two schemes in `LSApplicationQueriesSchemes` too. Leave it out in production code: the
client's `environment` picks the build.

---

## Caching

On by default. A cache hit costs **zero credits and does no network I/O**.

```swift
let result = try await client.checkScammer(query, source: .cacheFirst)  // default
result.origin  // .cache or .server
try client.cache.clear()
```

| Source | Behaviour with `detail: .minimal` (default) | Behaviour with `detail: .full` |
|---|---|---|
| `.cacheFirst` | fresh cache entry if there is one, otherwise the server (default) | always the server; the cache read is skipped |
| `.server` | always the server; the response still refreshes the cache | always the server; the response is **not** cached |
| `.serverFirst` | the server, falling back to the cache only when the failure is transient — a network error, 429 or 5xx. A 402 or 403 is raised, never masked by a cached verdict | always the server; a failure is raised, not degraded |
| `.cache` | cache only; a miss throws `TraciveError.cacheMiss` rather than answering empty | always `TraciveError.cacheMiss`; still no network call |

### Showing the check again on a transaction detail

A cache read answers "what does Tracive say about this account now". A transaction-detail screen asks
"what was this user shown before they sent the money" — a different question, and one the cache
cannot answer, because it keeps only the latest verdict per account and drops a clean one after an
hour. Record it against your own transaction id instead:

```swift
// Once the transfer exists and has a reference number.
try client.cache.writeTransactionCheck(result, for: "TRF26090814320771")

// Weeks later, on the detail screen. nil = no check on file; render nothing, never "no reports".
if let shown = try client.cache.readTransactionCheck(for: "TRF26090814320771") {
  renderSecurityCheckCard(shown)
}
```

Each record is a snapshot on its own 90-day retention, so a later check of the same account cannot
rewrite an older transaction's card, and one check can be recorded against several transactions — the
second transfer to an account you already checked costs nothing and still gets a card. Full rules in
[Docs/caching.md](Docs/caching.md#recording-what-a-transaction-was-shown).

### `detail: .full` does not use the cache at all — in either direction

**It is never read.** Full-detail content is never stored, so serving a stored row to a `.full`
caller would return `comments` and `topChronologies` as `nil` — indistinguishable from "the server
answered in full and there are no incidents on file". A screen rendering "no incident reports" from
that is showing a wrong fraud answer, not a stale one, so the SDK does not do it.

**It is never written either**, for a separate reason worth knowing before you file a bug about it.
The row key is the query alone, with no locale in it, and the stored projection keeps `tags` and
`disclaimer`. Only a `.full` request sends a `locale`. Storing one would file locale-specific text
under a locale-less key, and the next `.minimal` check — which sends no locale — would read it back
as if it were the default: a legal disclaimer rendered in a language the user never asked for.

What that means for you:

```swift
// `origin` is always `.server` here, so nil really does mean none on file.
let result = try await client.checkScammer(query, detail: .full)
render(result.comments ?? [])
```

Three consequences worth planning for. A `.full` request is never free — budget a round trip and a
credit for each one, and ask for `.minimal` when a risk tier is all you are going to render. A
`.full` request also does not warm the cache, so a `.full` check followed by a `.minimal` check on
the same query costs two credits, not one; if you want both, do the `.minimal` one first. And a
`.full` request offline fails rather than degrading: catch it and fall back to `.minimal` yourself
if a partial answer is better than none for your screen.

Default TTLs: `HIGH` 30 days, `ELEVATED` 7 days, `CAUTION` 24 hours, `NONE` 1 hour. A `NONE` verdict
is the one most likely to go stale — today's clean number is tomorrow's scammer — so it is held for
the shortest time. A QRIS result lasts 24 hours at most, whatever its tier, so a report withdrawn
after an appeal or a new reply from the owner reaches your app within a day;
`CachePolicy.qrisMaxTtl` can shorten that, never lengthen it.

What is stored: `SHA-256(searchQueryIndex)` as the row key, and an AES-GCM-sealed JSON payload. The
raw phone number, email or account number is **never** written to disk. Neither is full-detail
content (`topChronologies`, `comments`), nor `billing`, nor `checkId` — which is why the call-out
above routes `detail: .full` past the cache entirely.

Details, threat model and tuning: **[`Docs/caching.md`](Docs/caching.md)**.

---

## Things that will cost you money or trust if you get them wrong

### Do not call `credits()` before every check

```swift
// Wrong: two API calls per transaction, forever.
let credits = try await client.credits()
if credits.subscriptionCredits > 0 {
  let result = try await client.checkScammer(query)
}

// Right: one call, and let the server tell you.
do {
  let result = try await client.checkScammer(query)
} catch TraciveError.insufficientCredits(let which, _) {
  showTopUp(for: which)
}
```

A pre-flight balance check doubles your request volume and is *still* racy — the balance can change
between the two calls. Handle the 402 instead. `credits()` is for a settings screen, not a hot path.

### Do not retry a check without an `Idempotency-Key`

A `checkScammer` that failed on a 5xx or a timeout may well have been charged. Retrying it blind can
charge the user twice for one lookup. The SDK never auto-retries a check for exactly this reason. If
you retry, pass the same key both times:

```swift
let key = UUID().uuidString
let result = try await client.checkScammer(query, idempotencyKey: key)
// …a retry of *this* check reuses `key`, and the server collapses the duplicate.
```

The request always carries *some* `Idempotency-Key`: when you supply none, the SDK generates a
per-call one (prefixed `sdk-`). That exists so the SDK's own replay after a 401 token refresh can be
collapsed server-side — it is not a retry budget, and it cannot deduplicate across your own process
restarts. Supply your own key, derived from your transaction, whenever you intend to retry.

### Surface the disclaimer

`CheckResult.disclaimer` is not decoration. Tracive's data is community-submitted, and a UI that
presents it as a verdict of fact — rather than as reports from other users — misrepresents it and
exposes you and us. Show it wherever you show the result.

### Never complete the OAuth flow in a `WKWebView`

The SDK opens the authorize URL with `UIApplication.open` as a Universal Link. Do not route it
through an in-app web view: Universal Links do not fire from one, so the flow simply will not
complete — and RFC 8252 forbids it anyway, because an in-app web view can read the user's Tracive
credentials as they type them. See **[`Docs/oauth.md`](Docs/oauth.md)**.

---

## Errors

Everything throws `TraciveError`. The interesting cases:

| Case | Meaning | What to do |
|---|---|---|
| `.insufficientCredits(which:info:)` | 402 | prompt for a top-up |
| `.rateLimited(retryAfter:info:)` | 429 | back off by `retryAfter`. Never retried automatically, on any request. When `error.isDailyQuotaExceeded` is `true` a daily allowance is spent (the connection's daily quota, its account reads, or the sandbox org cap) and `retryAfter` points at 00:00 UTC: tell the user to try later |
| `.grantRevoked` | the whole grant is gone | tokens are already cleared; restart consent. **Do not retry** |
| `.expiredToken` | refresh failed | restart consent |
| `.invalidToken` | no usable grant is stored. `info.code` says which: `no_grant` — nobody has authorised yet; `unusable_grant` — the stored record lost its access token and had no refresh token left to renew from | call `authorize()`. Nothing was sent to the server, so no call was billed. Worth logging `unusable_grant` separately: it points at local storage, not at the user |
| `.missingScope` / `.detailNotPermitted` | 403 | your client is not entitled to that call |
| `.unsupportedInputType` | 400: your organisation cannot look up that query type — today, a QRIS in production without an agreement that covers it. Nothing was charged | do not offer that check |
| `.userCreditNotPermitted` | 403 on a check: your contract does not let you charge the user's subscription credits | contact Tracive; retrying will not help |
| `.translationNotPermitted` | 403 on a `.full` check with a non-English `locale`: your contract withholds translation, or the user has no premium subscription | check again without `locale` for the English result |
| `.cacheMiss` | `.cache` source with nothing fresh stored — or with `detail: .full`, which no row can answer | go to the server |
| `.network(cause:)` | no HTTP response at all | offline; see the idempotency note above before retrying |
| `.notImplemented` | Proxy mode, today | use OAuth mode |

An error code this SDK does not recognise never crashes and is never swallowed: it arrives as
`.server` or `.unknown` still carrying the server's raw code, so a future-version code shipped after this
release still reaches you intact.

---

## Privacy

- The raw identifier is never persisted. Cache rows are keyed by `SHA-256(searchQueryIndex)`.
- Cached payloads are encrypted with AES-GCM under a key held in the Keychain, Secure Enclave-backed
  where the device has one, and marked `ThisDeviceOnly` so it never travels in a backup.
- Tokens live in the Keychain — never `UserDefaults`, never a plist, never a file.
- `TraciveQuery`, `CheckCacheKey`, `ProxyConfiguration`, `TraciveQueryError` and `ReportAttachment`
  all redact themselves in `description`, so a stray `print`, `os_log` interpolation or crash report
  cannot leak an identifier, a receipt or a bearer token.
- `openReportForm` writes its package (identifier, date, receipts) to the app's temporary directory
  for the "Open in" sheet, and deletes it at the start of the next call. It logs nothing.
- **`signOut()` clears the cache too.** It revokes the grant, drops the tokens, and empties the
  encrypted result store. Those rows were fetched under the departing user's grant and are keyed by
  `SHA-256` of a phone number or an email address — a small enough search space to brute-force
  offline — so leaving them behind would let the next person on a shared device confirm which
  identifiers the previous one checked.

  ```swift
  await client.signOut()   // grant, tokens and cached verdicts, all of it
  ```

  If you deliberately want a warm cache to survive a re-login on a single-user device, drop only the
  grant with `await client.oauth?.signOut()`, which touches nothing else.

---

## Documentation

| | |
|---|---|
| [`Docs/architecture.md`](Docs/architecture.md) | the diagram set: components, consent, tokens, cache routing, folding |
| [`Docs/integration.md`](Docs/integration.md) | wiring it into an app, end to end |
| [`Docs/extended.md`](Docs/extended.md) | in-app reporting, with Tracive's screens or your own UI |
| [`Docs/oauth.md`](Docs/oauth.md) | the consent flow, PKCE, token refresh, sign-out |
| [`Docs/caching.md`](Docs/caching.md) | storage format, encryption, TTLs, threat model |
| [`Docs/proxy-contract.md`](Docs/proxy-contract.md) | phase 2 Proxy mode, for planning |
| [`SECURITY.md`](SECURITY.md) | reporting a vulnerability |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | what the extended products embed |
| [`Docs/RELEASING.md`](Docs/RELEASING.md) | cutting a release, and why the tag is the package |
| [`CHANGELOG.md`](CHANGELOG.md) | what changed |

---

## Development

```bash
swift build --target TraciveSDK
swift test --filter TraciveSDKTests    # 100% offline: no network, no Keychain, no real server
```

The tests use `EphemeralCacheKeyStore` rather than the real Keychain, because a `swift test` binary
is unsigned and Keychain access from one either fails outright or prompts a human — and a test that
can prompt is a test that hangs CI.

That "100% offline" is **enforced, not just intended**: `OfflineGuaranteeTests` scans the test
sources and fails the build if any test constructs `URLSessionHTTPTransport` or the production
`KeychainCacheKeyStore()`, or calls `SQLiteCheckCache(…)` without a `keyStore:` or `TraciveClient(…)`
without a `cache:` — the two defaults that would otherwise reach the Keychain and Application
Support one omitted argument at a time.

`SQLiteCheckCache.schemaVersion` is the invalidation lever: bump it and every stored row is dropped
on the next launch. Do that whenever the payload shape or the encryption format changes.

---

## Versioning

SemVer, `0.x` until the API freezes. Until then, minor versions may make breaking changes; they will
be listed in `CHANGELOG.md`.

A version is a git tag — SwiftPM resolves `from:` against them, so it is public the moment it exists
and never moves after that. Its GitHub release carries the `TraciveReportCore` binary. Cutting one
is a workflow dispatch:
[`Docs/RELEASING.md`](Docs/RELEASING.md).

## Licence

Apache-2.0. See [`LICENSE`](LICENSE).
