# Mirror I/O beta update feed — `main` (archive mirror)

**`main` is NOT a client feed surface.** The only supported update surface is GitHub Releases:

    https://github.com/palithabw/mirrorio-beta-feed/releases/latest/download/manifest.json

The product reads only `releases/latest/download/` (see `docs/UPDATE_FEED_OPERATIONS.md` §1a in
`palithabw/mirrorio`, the REL-04 decision). Do not point clients at `raw.githubusercontent.com/…/main/`; it is
not a supported channel and this copy may lag a newer release.

## What is here

- `manifest.json` + `manifest.json.sig` — byte-for-byte copies of the signed assets on the current release
  (`v0.20.6-beta33`, version `0.20.6`, zip SHA-256 `7cb27deb78624f9b140f23862448323a9408f9fce00c1be0f3b7d0373bf092bb`,
  manifest SHA-256 `4817a737dd4fa5843c8f5eb4ee86f3108f09fccccc0731db6465962699ae3751`). The manifest's
  `downloadURL` points at `releases/latest/download/`, so even this copy resolves to the release, never to a
  file on this branch. It is kept so the feed metadata is inspectable in git; nothing should consume it.
- `mirrorio-0.20.1.zip` — historical residue from the deprecated 0.20.1 mirror (SHA-256
  `7729fdc128517b29eb07e62dd9cf44144557d3635a514ae6e36264177f117908`). It is **not** referenced by
  `manifest.json` and must not be installed; 0.20.1 remains available on its own release tag if history is
  needed.

## Signing state

The beta packages are **ad-hoc/unsigned and not notarised** (no Developer ID). `manifest.json` is signed with
the Ed25519 update key; verify it with `scripts/verify-update-feed.mjs` from `palithabw/mirrorio` (public key:
`app/Sources/MirrorIOServiceKit/Resources/update-public-key.txt`) before trusting any feed bytes.
