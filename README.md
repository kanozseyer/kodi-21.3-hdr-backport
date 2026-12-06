# Kodi 21.3 Omega – tvOS HDR backport

This repository is for an experimental backport of the Kodi tvOS HDR10/HLG presentation work to the Kodi 21.3 Omega code line.

## Goals

- Preserve the Kodi 21.3 Omega base and add native tvOS HDR10 / HLG presentation.
- Keep the stock Kodi installation untouched by using a distinct application bundle identifier for the test build.
- Build an unsigned tvOS IPA on a GitHub-hosted macOS runner; signing remains the user's responsibility through Sideloadly.

## Important status

The Kodi 21.3 source backport is committed in `patches/0001-kodi-21.3-tvos-hdr10-hlg.patch`. GitHub Actions has confirmed that the patch applies cleanly to the `21.3-Omega` tag. The macOS build and IPA packaging are still in progress; no completed IPA is available until the workflow finishes successfully and the artifact is inspected.

## Upstream reference

The upstream implementation is Kodi's tvOS HDR10/HLG change:
https://github.com/xbmc/xbmc/commit/f55d15d6f682e084ea6f9612183b81b59e016655

That change requires tvOS 17 or newer and a build made with the tvOS 17 SDK or newer. It does not provide Dolby Vision dynamic metadata or HDR10+ dynamic metadata.

## Build design

The intended pipeline will:
1. Check out the Kodi 21.3 Omega tag.
2. Apply a reviewed, compatibility-adjusted backport patch.
3. Build using a supported Xcode/tvOS SDK on a macOS runner.
4. Package a valid unsigned IPA with a distinct bundle identifier.
5. Upload the IPA as a GitHub Actions artifact.

The active workflow is `.github/workflows/build-tvos-hdr.yml`. It targets GitHub's hosted macOS 26 runner and produces an unsigned IPA artifact only after the build and archive checks pass. The source patch has applied cleanly to the exact `21.3-Omega` tag; the Xcode compile and packaging result are still pending.
