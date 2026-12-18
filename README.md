# Bssball public game verifier

No verifier binary exists yet. This repository will distribute official release
artifacts and their documentation only. The verifier source code is private.

The only planned verifier is a statically linked Linux executable for
`x86_64-unknown-linux-musl`. Browser commitment checks can confirm that
disclosed values match earlier commitments. They do not replay the game.

## Checking a future release

1. Choose a version from this repository's GitHub Releases. Download the
   verifier, release manifest and `SHA256SUMS` from that same release.
2. Check that the manifest identifies the expected version, target and
   verifier filename.
3. Compute the verifier's SHA-256 digest and compare it with the entry for
   that filename in `SHA256SUMS`. If any information is missing or differs,
   do not use the verifier.

Published releases will be immutable. Corrections will ship under a new
version so the original files remain available for repeat verification.

## Licensing and security

The [Bssball Public Verifier License](LICENSE.txt) covers permitted use and
redistribution. See [third-party notices](THIRD_PARTY_NOTICES.md) for release
notice information and the [security policy](SECURITY.md) for private reporting.
