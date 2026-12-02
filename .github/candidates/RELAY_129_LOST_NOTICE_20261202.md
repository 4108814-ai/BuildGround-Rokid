# Relay 1.2.9 candidate: recover from a notice whose close never arrives

Source: upstream Relay 1.2.1 `be1bb54a2cbdbc6655011e242fa931910abcb090` plus the three scripts of `relay-v1.2.8-bg` (`47315b87d7ba7045dba1eb73ef2cc80b4c07b768`), checked file by file
against the recorded 1.2.8 source, then `relay-lost-notice-20261202.patch` (`b2ee0025eac323bd7dbf29850e5d0c814a51c2af44dbf7dd17c545a58ddbe355`). versionCode 18 / versionName 1.2.9.

Defect: only the Glasses report that a notice closed. If Nexus stops there with a notice up, Relay queues every later
message until it is toggled. Observed on hardware 2026-12-02 (queue depth 3, cleared by toggling Relay).
Fix: when a message would be queued and nothing was sent to the band for the contract lifetime plus 30 s, the lost
notice is ended and the queue continues in order. Evaluated on message arrival only. No manifest or permission change.

Local evidence: the production runtime, policy and queue on a JVM harness (Android and SDK client stubbed):
3 of 8 scenarios fail before, 8 of 8 pass after. Policy JUnit test passes. The Android build was not possible locally.

The workflow runs only by manual dispatch from `candidate/relay-129-lost-notice-20261202`, publishes no release or tag, and uploads an artifact.
It reuses the registered `buildground-phone-local-apk-candidate.yml` file name; main is not modified.
Not verified: hardware. It does not address Nexus stopping on the Glasses or SPP.
