# Releasing the Swift SDK

A **maintainer** of this repository — `admin` or `maintain`, see [Who can release](#who-can-release) —
cuts a complete release with one workflow dispatch. It needs no registry account and no secret.

SwiftPM resolves `from: "X.Y.Z"` against this repository's git tags, so the tag *is* the package. The
tag is `X.Y.Z`, with **no `v`**. Its `Package.swift` downloads `TraciveReportCore.xcframework.zip` from
the GitHub release of the same version, so the two must appear together.

## Cut a release

The Kotlin SDK's `vX.Y.Z` comes first: its GitHub release carries the zip, and its run summary prints
the zip's SHA-256. The Flutter and React Native SDKs come after this one, because they download the
zip from here. All four share the version number.

1. **Point `Package.swift` at the new asset**, with the checksum from the Kotlin release:

   ```sh
   Scripts/swift-binary-target.sh https://github.com/pleistocent/tracive-sdk-swift/releases/download/X.Y.Z/TraciveReportCore.xcframework.zip <checksum>
   ```

   From this commit until the release is published, the package does not resolve on `main`. To build
   it meanwhile, use `--local`: see [CONTRIBUTING](../CONTRIBUTING.md#the-extended-products).
2. **Move the entries out of `## [Unreleased]`** in `CHANGELOG.md` into a `## [X.Y.Z] — YYYY-MM-DD`
   section. It becomes the GitHub release body. Merge both changes to `main`.
3. **Actions → Release → Run workflow** on `main`, with `version` = `X.Y.Z`. Tick `dry_run` to run
   every check without releasing.

| Stage | What it does |
| --- | --- |
| `authorize` | Refuses anyone who is not `admin` or `maintain`, and a real release from any branch but `main` |
| `preflight` | Refuses a malformed version, an existing tag, a missing changelog section, a `Package.swift` with the local path or another version's URL, and a Kotlin zip whose SHA-256 is not the one pinned |
| `verify` | Every gate in `ci.yml`, built against that zip |
| `release` | Drafts the release with the zip on the dispatched commit, publishes it, then checks the public tag and asset |

`verify` cannot use the URL in `Package.swift`, which serves nothing until the release is published.
It switches its own checkout to the local path instead. The commit that gets tagged is untouched.

## A released tag never moves

A tag is visible to every consumer the instant it exists, with no queue in between. Re-pointing it
silently changes what a partner who already pinned it compiles against. The fix for a bad release is
always the next version.

## Who can release

`workflow_dispatch` requires write access; the `authorize` job narrows that to `admin` and
`maintain`. A GitHub
[environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
with required reviewers would be stronger, since GitHub enforces it rather than a step. It is a
repository setting and is not set up.

## When something goes half-wrong

**It failed before the draft.** Nothing is public. Fix it and dispatch the same version again.

**It failed with a draft left behind.** Nothing is public, and there is no tag. A rerun refuses while
the draft exists, so delete it, then use **Re-run failed jobs**, which does not repeat the gates. The
zip is kept for a day; after that, dispatch again.

```sh
gh release delete X.Y.Z --repo pleistocent/tracive-sdk-swift
```

**Creating the draft answers 404 or 403.** The workflow's token may not release a commit whose
`.github/workflows` differ from `main`'s. Dispatch from the current `main`.

**The last check failed after publishing.** The version is public. Read which half is wrong in the
error, and ship the fix as the next version. Deleting the tag is not a clean undo: anyone who resolved
it has it in a `Package.resolved`.

## CocoaPods

Not supported, and there is no podspec.
