# Release history

Every version of ProxyFlow that reached Google Play (or is on its way), newest first: the verified commit, the green
runs that are its regression results, the date it reached production, and the crash rate Android vitals showed
over the 28 days after. Brief acceptance "each release includes changelog and regression-test results":
`scripts/release/check_release_ready.py` requires a row here and a section in `CHANGELOG.md` for the version being
built, and CI runs it on every push. The columns are fixed (the script reads them): a row with `pending` in the commit
or run columns is a release being prepared; `--release-run` refuses a pending commit or `android` run, `--production`
a pending `release` run too.

| Version | Verified commit | `android` run | `release` run | On Play (production) | Crash rate, 28 days | Rollout | Notes |
|---|---|---|---|---|---|---|---|
| 1.0.0 (11) | 11111c3 (`main`'s merge commit of pull request #22: Go 1.27.4 for GO-2026-6859, M12-87, and the licence D8; it supersedes 666ff5f, whose bundle was never uploaded) | 47102173243 (the push to `main`: attempts 3, 4 and 8 green on all ten jobs; attempts 1–2 (API 34), 5 (API 29), 6 (API 33) and 7 (API 29) each lost one device job to the lab — M12-91, M12-93, M12-94, M12-95) | 47123561606 (hand-started on `main` with the upload key, `docs/m11/signing.md` §5: attempts 1, 2 and 3 green; the bundle job's notice: workflow_dispatch on refs/heads/main, the certificate `B0:B2:43:04:…:FD:BB:69:30` matching the fingerprint given, the App Bundle verifying with it and the release APK one signer; smokes API 29 and 36; attempt 3's artifact `release-bundle-upload-key` has the digest `sha256:8c17575b7996fd9a6fe80f58212abe3daccf76becb3b4c34e1c76ed898b519aa`, kept until 2027-01-02; `app-release.aab` 15 895 807 bytes, SHA-256 `c3bd4dc13948aff0973a7fb07bada55a379952cacab21b3262fc5569a1861e8b`, mode=upload-key) | pending (closed testing first: `docs/m11/release-checklist.md` §4) | pending | Internal testing 2026-12-04 (the owner's list only; installed on the owner's phone from Play) | The first release; M1–M12; `docs/m11/release-notes.md`; defects in `docs/m11/defect-register.md`, `docs/m12/defect-register.md` and the registers of M4–M10. Superseded before upload: 666ff5f (android 42445311586, release 42447091832, bundle `e74f6075…67da2` — not to be uploaded: built with go1.27.3, M12-87) and M11's 75ce907 (M12 changed the Help text after it); `docs/m12/M12-acceptance-report.md` |

## What a row's runs are

- **`android` run**: the build job (651 JVM tests, Lint, the screenshots with their accessibility checks, the release
  manifest, OSV, the evidence scripts' tests, the listing and asset checks, the data-behaviour lock, the release
  readiness) and the eight device jobs (API 29–36: the instrumented tests, M8's failure injection, M10's scenarios and
  every evidence script of M5–M10 against the lab with packet captures) — the regression suite of
  `docs/m12/qa-process.md`.
- **`release` run**: the signed bundle, its verification, and the signed-bundle smoke on API 29 and 36 — green in three
  attempts of the same commit for a release (the project's rule since M5).
- **Crash rate**: Play Console → Quality → Android vitals → Crashes and ANRs, the *crash rate* (the share of daily
  active users who had a crash) over the 28 days after the production date, and the *user-perceived crash rate*
  beside it; the bar is 0.2 % (the 99.8 % crash-free bar of `docs/m10/compatibility-matrix.md` §4 in vitals'
  terms) and Google's bad-behaviour threshold for the user-perceived rate. Written in by the owner; "no figure" when vitals
  showed none (too few daily users).
- **Rollout**: the staged-rollout steps the release went through and their dates (`docs/m12/rollback.md`): e.g.
  "5 % 2026-12-01 → 20 % 12-03 → 50 % 12-05 → 100 % 12-08", or "halted at 20 % 12-04 (M12-x), superseded by 1.0.1 (12)".

## Tags

Each production release is tagged `v<versionName>` on **the verified commit** — the row's commit, the one on `main`
whose `android` run is green three times; the `release` run builds `main`'s head, which may be that commit plus
docs-only commits (`qa-process.md` §1) — `git tag -a v1.0.0 <the row's commit> -m "1.0.0 (11)"`, pushed with
`git push origin v1.0.0`, so the changelog's links resolve and a hotfix branch has a base.
