# Phone06 candidate: Phone04 plus Glasses release tags

Parent: `0552dad2d93d2c070a7ffb653c1550d37c15382f`. The existing Phone04 composition is unchanged; only
`nexus-phone-glasses-updater-tags-20261202.patch` (`f7e4efeac5307222ef1f74d34b9b59cb57262bca2f05de10ef6fd6fa81887d55`) is added. Session recovery and DIAG02 retention are intentionally absent.

Defect: the Phone resolver accepted only `vX.Y.Z` tags, so `nexus-glasses-vX.Y.Z` releases after Glasses
1.4.18 were never offered. GLASSES now also accepts exactly `nexus-glasses-vX.Y.Z`. Phone updates, app history,
draft/prerelease filters, asset name, digest and package checks, and the CXR installer are unchanged.

The workflow runs only by manual dispatch from `candidate/nexus-phone06-updater-20261202`. It builds the Phone only and keeps Phone04's picker
pin to Glasses DIAG01 (`c7fa1cba...`). All earlier gates remain, plus the 16 resolver tests before signing.

Local evidence: the real test class failed before (1.4.18 instead of 1.4.30) and passed after (16/16), run with
JUnit on Gradle-compiled classes. The full Gradle unit-test task could not run offline (missing aapt2 artifact).

Limits: no hardware validation. Upgrading Glasses 1.4.26 -> 1.4.30 is effectively one-way. It is not shown to
repair SPP; the remote RFCOMM channel close is unexplained. Phone rollback: Phone04 `3e0af857`.
