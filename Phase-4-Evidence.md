# Phase 4 evidence

> **Pending verification.** The formal Rocky check of commit `959fed2` did **not** pass (88 passed, 10 failed, 1 skipped). Fixes are committed in `bfd1158` but have **not** passed a formal gate. Nothing on this page replaces a gate receipt. All account names (gatea, p4v, …) and figures below are fictional test data.

## Formal gate receipt (Rocky 4a, commit 959fed2)

- Verdict: **FAIL — PASS 88, FAIL 10, NOT_RUN 1.**
- Proof artifact: `harness/gate-receipts/rocky-4a-959fed2/` (`receipt.md`, `receipt.tsv`, `raw.log`, `run.log`) in the repository working tree.
- Candidate: commit `959fed2be64fcd30d9d685d41620c3ae0de7256d`.

## Row-group results

Each group names its verdict at `959fed2`, any fix, the proof artifact, and exactly one status word.

| Row group | Verdict at 959fed2 | Fix commit / test | Proof artifact | Status |
| --- | --- | --- | --- | --- |
| Phase 1 ladder (S, H, J, F, G, A, B, C, D, E) + Z1 leak scan | PASS | — | `harness/gate-receipts/rocky-4a-959fed2/receipt.tsv` | PROVEN |
| X3 Grafana screenshots (5 shots, manifest verified) | PASS | — | `receipt.tsv` row X3 | PROVEN |
| Z4a extended leak scan (112 values, 0 hits) | PASS | — | `receipt.tsv` row Z4a | PROVEN |
| U1–U5 sign-in and roles | PASS | — | `receipt.tsv` | PROVEN |
| U8 Prometheus lifecycle | PASS | — | `receipt.tsv` | PROVEN |
| U12–U14 outage and recovery | PASS | — | `receipt.tsv` | PROVEN |
| U16–U19 mTLS, realm, collisions | PASS | — | `receipt.tsv` | PROVEN |
| U21a–U21b network surface | PASS | — | `receipt.tsv` | PROVEN |
| U24–U26 rotation, Kafbat, sessions | PASS | — | `receipt.tsv` | PROVEN |
| U29 idle and control | PASS | — | `receipt.tsv` | PROVEN |
| U6 Grafana admin check | FAIL (`admin_control=FAIL`) | `bfd1158` (`api_json` in `scripts/gate/phase4_grafana.py`) | `receipt.tsv` row U6; [fix at bfd1158](https://github.com/bso-d/Krate/blob/bfd1158ebf4d9417381b7265e7b3eb2c34804f58/scripts/gate/phase4_grafana.py) | PENDING |
| U7 monitoring writes/reads | FAIL | none committed — needs live bytes | `receipt.tsv` row U7 | PENDING |
| U9 gate harness crash (`TypeError`) | FAIL | `bfd1158` (format fix + regression test in `scripts/check-identity.py`) | `receipt.tsv` row U9; [test at bfd1158](https://github.com/bso-d/Krate/blob/bfd1158ebf4d9417381b7265e7b3eb2c34804f58/scripts/check-identity.py) | PENDING |
| U10 disabled sign-in refused | FAIL (`signin_disabled_refused=FAIL`) | `bfd1158` (`kc_refusal_reason`) | `receipt.tsv` row U10; fix in `scripts/gate/phase4_grafana.py` at `bfd1158` | PENDING |
| U11 logout (`rc=1`) | FAIL | `bfd1158` (`krate_locked` retries lock only) | `receipt.tsv` row U11; fix in `scripts/gate/phase4_grafana.py` at `bfd1158` | PENDING |
| U15 origin / ws / ui | FAIL (`origin/ws/ui=FAIL`) | partial: `api_json` covers origin; ws/ui need live bytes | `receipt.tsv` row U15 | PENDING |
| U20 renewal / successor | FAIL (`creation/renewal/successor=FAIL`) | none committed — needs live bytes | `receipt.tsv` row U20 | PENDING |
| U22–U23 rollback blast radius | FAIL | none committed — needs live bytes | `receipt.tsv` rows U22, U23 | PENDING |
| U27 session-max scaffold | NOT_RUN | — | `receipt.tsv` row U27 | PENDING |
| U28 residual probe (p4-reach 400) | FAIL | `bfd1158` (`api_json`) | `receipt.tsv` row U28; fix in `scripts/gate/phase4_grafana.py` at `bfd1158` | PENDING |

**The bfd1158 fixes are COMMITTED + statically proven, NOT Rocky-proven — say exactly that: committed and statically proven, not proven on Rocky.**

Full fix commit: `bfd1158ebf4d9417381b7265e7b3eb2c34804f58` (“fix: Rocky 4a gate-code defects behind U6/U9/U10/U11/U15/U28 FAILs”, branch `feat/keycloak-phase4`).

## Static proof for the bfd1158 fixes (not a gate)

- `harness/phase4/rocky-fix-verify/probe.py` + `probe.log`: **10/10 PASS, `FAILURES: none`** (working-tree files, not in commit `bfd1158`). Independently re-ran: 10/10 in ~0.3 s.
- `scripts/check-identity.py` includes the U9 regression test (runs the shipped `u9_body` expression); green per the `bfd1158` commit message.
- Hosted checks on PR #42 at `bfd1158`: **12 checks pass** (validate, Analyze actions/python, kraft ×4, zk ×4, CodeQL), verified with `gh pr checks 42`.

## Rocky-failure narrative (plain words)

**What broke.** Four of the ten failures were bugs in the test scripts, not in Krate itself: the scripts sent form-encoded data where Grafana's API expects JSON (U6 admin check, U15 origin check, U28 probe creation); the U9 evidence formatter crashed on its own inputs (`TypeError`); the U10 check misread a disabled-account page as a failure; and the U11/U10 logout raced the scripts' own command lock. The other failures (U7, U15 ws/ui, U20, U22, U23) need live Rocky output to diagnose — the saved logs were cut short and helper state was gone.

**What the fix changes.** Commit `bfd1158` fixes only the script bugs: JSON-encode API bodies while keeping caller headers, parse the re-shown disabled-account form as a refusal, retry lock contention only (6×10 s), and format three-part evidence. It touches `scripts/gate/phase4_grafana.py` and `scripts/check-identity.py` (78 insertions, 7 deletions); no product code changes.

**What the rerun will decide.** A targeted Rocky re-check with state preserved will show whether the script fixes turn U6/U9/U10/U11/U15-origin/U28 green, and will produce the live output needed to diagnose U7/U15-ws-ui/U20/U22/U23. Until then every FAIL row above stays PENDING.

## Screenshots

No Rocky screenshots exist: `harness/gate-receipts/rocky-4a-959fed2/` holds only `raw.log`, `receipt.md`, `receipt.tsv`, `run.log`. No screenshot files were copied or referenced.

- *[Placeholder: Grafana admin-control screenshot — will come from row U6 of the Rocky re-run receipt.]*
- *[Placeholder: Grafana origin/ui screenshot — will come from row U15 of the Rocky re-run receipt.]*
- *[Placeholder: Perses issuer-migration screenshot — will come from the Perses rows of the next formal gate.]*

The illustrated [sign-in guide](Sign-in-and-dashboards) uses Mac-test screenshots only; they illustrate steps, not evidence.
