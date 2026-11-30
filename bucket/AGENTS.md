# Scoop bucket

## Purpose

- Personal Scoop bucket that installs the released kbots CLI on Windows. The
  manifest downloads `kbots-<tag>-windows-x86_64.exe` from the public GitHub
  release and exposes the `kbots` / `kb` shims. No build, no Bun or Rust
  toolchain, no source tree.

## Ownership

- `bucket/kbots.json` is the only published artifact in this folder. Other JSON files at the repo root are not Scoop manifests.

## Local Contracts

- `version`, `url` and `hash` always move together. `url` is
  `releases/download/v<version>/kbots-v<version>-windows-x86_64.exe#/kbots.exe`
  and `hash` is the SHA-256 of that exact asset (GitHub reports it as the
  release asset `digest`).
- `autoupdate.hash.url` reads the `kbots-v<version>-windows-x86_64.exe.sha256`
  the release workflow publishes next to the exe; a release without that asset
  cannot autoupdate, so the workflow keeps writing it.
- Only SemVer `v*.*.*` tags are releases. `checkver` matches `v<digits>.<digits>.<digits>`,
  so the `deploy/YYYY.MM.DD.n` tags never feed the manifest.
- No `depends`: the CLI is a single static exe. The daemon is not part of the
  release asset yet - it still runs `bun run daemon` from a source checkout, and
  the manifest notes say so instead of installing a toolchain nobody uses.
- Shims: `kbots`, `kb` (alias of `kbots.exe`). The TUI and GUI exes are only
  published once the release workflow uploads them.
- The install never starts a daemon.

## Work Guidance

- To bump the installed version, wait for the `v<version>` release, copy its
  version and the asset `digest` into the manifest, then run the verification
  below. Do not create a deploy tag just to bump the bucket.
- The manifest is referenced by the `kbots` bucket entry in the `skoopub` repo's
  `scoop.json`; keep the version in sync when that repo is updated.
- The daemon's repo root lives in `%USERPROFILE%\.local\state\kbots\client.json`
  and is written by `install.ps1` for source installs, not by this bucket.

## Verification

- `scoop install kbots/kbots`, then `kbots --help` and `kb --help`.
- `Get-Content bucket/kbots.json -Raw | ConvertFrom-Json` to validate the manifest syntax.
- `scoop checkver kbots` reports the pinned version as current.

## Child DOX Index

- None.
