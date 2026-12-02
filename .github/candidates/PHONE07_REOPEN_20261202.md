# Phone07 candidate: reopen Nexus on the Glasses

Phone06 plus `nexus-phone-glasses-reopen-20261202.patch` (`7c11604cb2f9b423d11e7bdd0314adfbafaf57b52f7706dd111571e27c4fd2af`). No manifest or permission change. Runs only by manual dispatch from `candidate/nexus-phone07-reopen-20261202`; no release
or tag. Phone only; the local APK picker still pins Glasses DIAG01.

Why: SPP drops while the phone still reaches the Glasses (CXR and Bluetooth up); opening Nexus on the Glasses restores it.
What: after SPP has been down for 10 s, with the phone audio mode normal for 10 s, Glasses not reported as taken off, the hub on
and no Glasses install running, the phone opens Nexus once over CXR. At most three opens (pauses 60 s and 5 min) until SPP has
held for five minutes. Switch: Settings, Maintenance, "Reopen Nexus automatically" (on by default). Audio mode is read only.

Local evidence: the phone module compiles, 9 of 9 policy tests pass, each of 8 deliberate mutations fails a test. The
Robolectric switch test and the settings screen were not run locally. No hardware validation.

Limits: it also reopens Nexus after the user leaves it on purpose; it does not explain or fix the stop on the Glasses, and a
Nexus that stops again at once ends the attempts. Detection of a call answered on the Glasses is unverified.
