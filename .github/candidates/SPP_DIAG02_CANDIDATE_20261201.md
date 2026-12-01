# SPP DIAG02 candidate: session recovery + diagnostic retention

Label: `SPP_DIAG_02_20261201`. Diagnostic candidate only; no physical PASS is claimed.

## Why

Phone04 evidence (2026-11-12) shows Phone `connect()` failing fast with no session ever
created while the Phone believed the glasses BT link was up: no accepting RokidBus listener
on the Glasses at that time. Opening Nexus on the glasses can only help by creating,
promoting or foregrounding the Glasses process, because hub/listener start is one-shot per
process. The open question is whether the Glasses process dies, is force-stopped or frozen.

The DIAG01 journal kept rows for 5 minutes only, at restore, in the ring and in the Phone's
reply validation. A dead link is usually noticed and Nexus reopened later than that, so the
new process could not show how the previous one ended. DIAG02 keeps the same 64-row/24 KiB
bounded journal for 12 hours; nothing else about collection changes.

## Layers (applied by the workflow in this order)

1. Existing diagnostic composite from `0552dad2d93d2c070a7ffb653c1550d37c15382f`
   (unchanged steps, same pins).
2. `nexus-spp-session-recovery-20261112.patch`
   `0f405f9f4abd096ce5d5f6b0a465185c2b4eb5e38bb13e78845a1c2b008a3162` (four files).
3. `nexus-spp-diag-retention-20261201.patch`
   `97feeb81eddae0ccd1179a53d5786a5163852bdfd315c5c4042631cdd78bb317`
   (`SppDiagnostics.kt` TTL 5 min -> 12 h, BUILD label; two added tests).

`spp-diag02-layers-20261201.json` holds LF-normalized before/after hashes for all six files.
`spp-session-recovery-20261112.json` hashed the Windows composite's raw bytes (two baselines
were CRLF), so it is kept for provenance only and is not used for CI checks. The LF baselines
match the DIAG01 CI source proof and the existing workflow checks.

## Workflow

`.github/workflows/buildground-phone-local-apk-candidate.yml` on this branch is derived from
main's diagnostic-pair workflow by exact edits. It runs only by manual dispatch with
`ref = candidate/nexus-spp-diag02-20261201`. Main is not modified. Added gates before any key is
decoded: layer hash checks, unchanged manifests, 17 diagnostic contract tests (was 15),
20 session-recovery regressions using the Kotlin compiler classpath the build already
resolved (`kotlin-compiler-classpath.init.gradle`). `verify-spp-diag02-artifact.py` is the
DIAG01 verifier with the label changed and DIAG01 asserted absent from dex. The Glasses APK is
built first; its SHA-256 is pinned into the Phone picker before the Phone build, as before.

Outputs: `NEXUS_GLASSES_SPP_DIAG02_2026-12-01.apk`, `NEXUS_PHONE_05_SPP_DIAG02_2026-12-01.apk`,
versionCode 10430/10426, release certificate
`55b22185392b8c1f084c3dec58bb0f342ece7102289556ae23cadee6ccec2097`, artifact retention 14 days.
`latest` and releases are not touched.

## Local verification (2026-12-01, offline, JDK 21 / SDK 36 / Gradle 9.5.1)

- Retention test fails before the change (prior-epoch row lost) and passes after: 17/17.
- `:phone-hub:compileDebugKotlin` and `:glasses-hub:compileDebugKotlin`: exit 0.
- 20/20 session regressions via the same Gradle-resolved compiler classpath approach.
- The new layer step was executed locally on a reconstructed pre-session composite: all
  baselines matched, both patches applied, six results equal the compiled sources.

## Install and rollback (only after separate authorization)

Install both or neither: the Phone reply validator requires the same label as the Glasses.
Phone by `install -r`; Glasses through the Phone -> CXR installer. Rollback without data
loss: Phone04 `3e0af8573143d1cb30bded75318d1b5b0ad8cf2eb3773bb58515ef93f0abb99e`,
Glasses DIAG01 `c7fa1cba492116645dcd9f22f6a3340d35a526f7244d32d17605daaca54a137e`.
Existing-dot Call remains UNSUPPORTED.
