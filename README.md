# blood-verify-patterns

Five production-domain formal state machines written in [`anomalyco/blood`](https://github.com/anomalyco/blood) `v0.0.23` using `pkg/verify` (exhaustive BFS model checking) and fail-first `verify.breaks` mutation gates under `caps: []` (zero filesystem, network, or database authority at compile time).

## Scope and Honesty Boundary

These models verify **design invariants**, not production implementations. A verified state machine can still be implemented incorrectly in application code.

Per upstream `SECURITY.md`, Blood `v0.0.23` keeps `pkg/tls`, `std.crypto`, and `pkg/jwt` in unaudited pre-alpha and uses an unseeded default hash map (use `SecureMap` for untrusted keys). Keep it out of production network, auth, and regulated patient-data backends today; as a `caps: []` local formal verification and deterministic simulation lab, `pkg/verify` is immediately useful.

## Models Included (5 Models, 1,016 States, 3,094 Transitions, 23 Invariants, 23/23 Mutants Caught)

- `fintech_payout_fsm.blood`: SPEI/cash payout settlement, expired cash fee retention, signed return transitions, and concurrent double-refund prevention (`40` reachable states, `4` invariants, `4/4` injected bugs caught).
- `messaging_failover_fsm.blood`: Dual-lane messaging failover with clock-jump effect layers and lease split-brain prevention (`315` reachable states, `4` invariants, `4/4` injected bugs caught).
- `clinical_dictation_fsm.blood`: Clinical voice dictation record locking, cross-patient contamination guards, and consent invariants (`394` reachable states, `5` invariants, `5/5` injected bugs caught).
- `saas_trial_billing_fsm.blood`: Cardless 5-day trial grant, anti-trial-farming on reused mailboxes, webhook takeover guards, and non-activating event gating (`27` reachable states, `5` invariants, `5/5` injected bugs caught).
- `ai_spendcap_isolation_fsm.blood`: Fail-closed daily/monthly AI spend caps, cross-tenant PHI isolation, and external-training PII/PHI exclusion gates (`240` reachable states, `5` invariants, `5/5` injected bugs caught).

## Quickstart

Requires `anomalyco/blood` `v0.0.23` (note: distinct from `jkindrix/blood`).

```bash
blood pkg lock
blood check
blood test
```

Expected output:

```text
ok listed=0 picked=14 executed=14 passed=14 failed=0 skipped=0 refused=0 cached=0
```

## License

MIT
