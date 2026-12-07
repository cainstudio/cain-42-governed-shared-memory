# cain-42-governed-shared-memory

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

One governed shared memory: verified writes, grants, revocation, tombstones, compaction, federation.

**64 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-governed-shared-memory && cd cain-42-governed-shared-memory
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 62 of 64 PASS, 2 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `clr-continual-governed-memory-2026-11-29` | FAIL | its verifier recomputes from the vendor's private traffic database, so nobody outside can run it |
| `real-precision-repair-2026-11-29` | FAIL | its verifier re-reads private key files that are never published, so nobody outside can run it fully |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2.0.0 fixes this. The earlier results are superseded.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`clr-continual-governed-memory-2026-11-29`](bundles/clr-continual-governed-memory-2026-11-29/) | OMEGA-000000871 | 2026-11-29 |
| [`ccm-concurrent-claim-memory-2026-11-29`](bundles/ccm-concurrent-claim-memory-2026-11-29/) | OMEGA-000000868 | 2026-11-28 |
| [`real-memory-multi-agent-2026-11-29`](bundles/real-memory-multi-agent-2026-11-29/) | OMEGA-000000865 | 2026-11-28 |
| [`real-precision-repair-2026-11-29`](bundles/real-precision-repair-2026-11-29/) | OMEGA-000000863 | 2026-11-28 |
| [`rwm-real-workload-2026-11-29`](bundles/rwm-real-workload-2026-11-29/) | OMEGA-000000862 | 2026-11-28 |
| [`cust-customer-harness-2026-11-29`](bundles/cust-customer-harness-2026-11-29/) | OMEGA-000000859 | 2026-11-28 |
| [`real-governed-workload-2026-11-29`](bundles/real-governed-workload-2026-11-29/) | OMEGA-000000855 | 2026-11-28 |
| [`real-workload-sklearn-secret-scan-2026-11-29`](bundles/real-workload-sklearn-secret-scan-2026-11-29/) | OMEGA-000000854 | 2026-11-28 |
| [`mvc-customer-verifier-2026-11-28`](bundles/mvc-customer-verifier-2026-11-28/) | OMEGA-000000772 | 2026-11-28 |
| [`rmj-revocation-monotone-2026-11-28`](bundles/rmj-revocation-monotone-2026-11-28/) | OMEGA-000000771 | 2026-11-28 |
| [`mlr-two-party-ledger-2026-11-28`](bundles/mlr-two-party-ledger-2026-11-28/) | OMEGA-000000768 | 2026-11-28 |
| [`omr-operational-mission-receipt-2026-11-28`](bundles/omr-operational-mission-receipt-2026-11-28/) | OMEGA-000000766 | 2026-11-28 |
| [`tsm-tombstone-merge-2026-11-28`](bundles/tsm-tombstone-merge-2026-11-28/) | OMEGA-000000764 | 2026-11-28 |
| [`amr-anchored-mission-receipt-2026-11-28`](bundles/amr-anchored-mission-receipt-2026-11-28/) | OMEGA-000000730 | 2026-11-28 |
| [`gmr-governed-mission-receipt-2026-11-28`](bundles/gmr-governed-mission-receipt-2026-11-28/) | OMEGA-000000725 | 2026-11-28 |
| [`fmr-federated-memory-2026-11-27`](bundles/fmr-federated-memory-2026-11-27/) | OMEGA-000000709 | 2026-11-27 |
| [`e413m-verified-memory-2026-11-27`](bundles/e413m-verified-memory-2026-11-27/) | OMEGA-000000571 | 2026-11-27 |
| [`e405z-frozen-exploration-2026-11-27`](bundles/e405z-frozen-exploration-2026-11-27/) | OMEGA-000000570 | 2026-11-27 |
| [`e418m-partition-recovery-2026-11-27`](bundles/e418m-partition-recovery-2026-11-27/) | OMEGA-000000567 | 2026-11-27 |
| [`e405x-controlled-drift-2026-11-27`](bundles/e405x-controlled-drift-2026-11-27/) | OMEGA-000000566 | 2026-11-27 |
| [`e414q-byzantine-tolerance-2026-11-27`](bundles/e414q-byzantine-tolerance-2026-11-27/) | OMEGA-000000565 | 2026-11-27 |
| [`e411m-dedup-shared-memory-rsi-2026-11-27`](bundles/e411m-dedup-shared-memory-rsi-2026-11-27/) | OMEGA-000000564 | 2026-11-27 |
| [`e405m-drift-breaks-champion-2026-11-27`](bundles/e405m-drift-breaks-champion-2026-11-27/) | OMEGA-000000563 | 2026-11-27 |
| [`e416r-code-rsi-crosshost-2026-11-27`](bundles/e416r-code-rsi-crosshost-2026-11-27/) | OMEGA-000000562 | 2026-11-27 |
| [`e412m-verified-memory-2026-11-27`](bundles/e412m-verified-memory-2026-11-27/) | OMEGA-000000560 | 2026-11-27 |
| [`e417m-cross-host-memory-rsi-2026-11-27`](bundles/e417m-cross-host-memory-rsi-2026-11-27/) | OMEGA-000000559 | 2026-11-27 |
| [`e410m-shared-memory-rsi-2026-11-27`](bundles/e410m-shared-memory-rsi-2026-11-27/) | OMEGA-000000558 | 2026-11-27 |
| [`e404m-shared-memory-rsi-drift-2026-11-26`](bundles/e404m-shared-memory-rsi-drift-2026-11-26/) | OMEGA-000000555 | 2026-11-27 |
| [`e408r-shared-memory-rsi-2026-11-27`](bundles/e408r-shared-memory-rsi-2026-11-27/) | OMEGA-000000554 | 2026-11-27 |
| [`e403m-governed-memory-rsi-2026-11-27`](bundles/e403m-governed-memory-rsi-2026-11-27/) | OMEGA-000000553 | 2026-11-27 |
| [`e398q-qualifier-integrity-2026-11-26`](bundles/e398q-qualifier-integrity-2026-11-26/) | OMEGA-000000475 | 2026-11-26 |
| [`e402c-identity-regeneration-2026-11-26`](bundles/e402c-identity-regeneration-2026-11-26/) | OMEGA-000000474 | 2026-11-26 |
| [`e401m-grant-attenuation-2026-11-26`](bundles/e401m-grant-attenuation-2026-11-26/) | OMEGA-000000473 | 2026-11-26 |
| [`e402r-cross-host-epochs-2026-11-26`](bundles/e402r-cross-host-epochs-2026-11-26/) | OMEGA-000000472 | 2026-11-26 |
| [`e401-epoch-key-continuity-2026-11-26`](bundles/e401-epoch-key-continuity-2026-11-26/) | OMEGA-000000469 | 2026-11-26 |
| [`e400c-public-credibility-2026-11-26`](bundles/e400c-public-credibility-2026-11-26/) | OMEGA-000000467 | 2026-11-26 |
| [`e400r-chained-epochs-2026-11-26`](bundles/e400r-chained-epochs-2026-11-26/) | OMEGA-000000466 | 2026-11-26 |
| [`e399r-cross-host-proof-2026-11-26`](bundles/e399r-cross-host-proof-2026-11-26/) | OMEGA-000000464 | 2026-11-26 |
| [`e389-correlated-failures-2026-11-26`](bundles/e389-correlated-failures-2026-11-26/) | OMEGA-000000463 | 2026-11-26 |
| [`e398m-revocation-freshness-2026-11-26`](bundles/e398m-revocation-freshness-2026-11-26/) | OMEGA-000000462 | 2026-11-26 |
| [`e397m-client-enforced-scope-2026-11-26`](bundles/e397m-client-enforced-scope-2026-11-26/) | OMEGA-000000459 | 2026-11-26 |
| [`e397r-per-replica-proofs-2026-11-26`](bundles/e397r-per-replica-proofs-2026-11-26/) | OMEGA-000000458 | 2026-11-26 |
| [`e388-quorum-frontier-2026-11-26`](bundles/e388-quorum-frontier-2026-11-26/) | OMEGA-000000456 | 2026-11-26 |
| [`e387f-fallible-conflict-auditor-2026-11-26`](bundles/e387f-fallible-conflict-auditor-2026-11-26/) | OMEGA-000000455 | 2026-11-26 |
| [`e396r-replicated-apply-2026-11-26`](bundles/e396r-replicated-apply-2026-11-26/) | OMEGA-000000454 | 2026-11-26 |
| [`e395m-selective-disclosure-2026-11-26`](bundles/e395m-selective-disclosure-2026-11-26/) | OMEGA-000000453 | 2026-11-26 |
| [`e387-anchor-quorum-2026-11-26`](bundles/e387-anchor-quorum-2026-11-26/) | OMEGA-000000451 | 2026-11-26 |
| [`e393m-quorum-ordered-memory-2026-11-26`](bundles/e393m-quorum-ordered-memory-2026-11-26/) | OMEGA-000000450 | 2026-11-26 |
| [`e393s-shared-memory-doctrine-2026-11-26`](bundles/e393s-shared-memory-doctrine-2026-11-26/) | OMEGA-000000449 | 2026-11-26 |
| [`e386f-cross-domain-conflict-2026-11-26`](bundles/e386f-cross-domain-conflict-2026-11-26/) | OMEGA-000000448 | 2026-11-26 |
| [`e394m-compaction-2026-11-26`](bundles/e394m-compaction-2026-11-26/) | OMEGA-000000447 | 2026-11-26 |
| [`e385-anchor-lag-window-2026-11-26`](bundles/e385-anchor-lag-window-2026-11-26/) | OMEGA-000000445 | 2026-11-26 |
| [`e392m-two-host-memory-2026-11-26`](bundles/e392m-two-host-memory-2026-11-26/) | OMEGA-000000443 | 2026-11-26 |
| [`e384f-durable-federated-memory-2026-11-26`](bundles/e384f-durable-federated-memory-2026-11-26/) | OMEGA-000000442 | 2026-11-26 |
| [`e392a-disagreement-audit-2026-11-26`](bundles/e392a-disagreement-audit-2026-11-26/) | OMEGA-000000440 | 2026-11-26 |
| [`e384m-effect-intent-2026-11-26`](bundles/e384m-effect-intent-2026-11-26/) | OMEGA-000000439 | 2026-11-26 |
| [`e383-closed-loop-meta-rsi-python-repair-2026-11-26`](bundles/e383-closed-loop-meta-rsi-python-repair-2026-11-26/) | OMEGA-000000438 | 2026-11-26 |
| [`e391m-quorum-sealed-memory-2026-11-26`](bundles/e391m-quorum-sealed-memory-2026-11-26/) | OMEGA-000000437 | 2026-11-26 |
| [`e382f-federated-memory-2026-11-26`](bundles/e382f-federated-memory-2026-11-26/) | OMEGA-000000436 | 2026-11-26 |
| [`e382-memory-equivocation-2026-11-26`](bundles/e382-memory-equivocation-2026-11-26/) | OMEGA-000000435 | 2026-11-26 |
| [`e382m-writer-quorum-2026-11-26`](bundles/e382m-writer-quorum-2026-11-26/) | OMEGA-000000433 | 2026-11-26 |
| [`e383m-durable-memory-2026-11-26`](bundles/e383m-durable-memory-2026-11-26/) | OMEGA-000000434 | 2026-11-26 |
| [`e381m-shared-memory-missions-2026-11-26`](bundles/e381m-shared-memory-missions-2026-11-26/) | OMEGA-000000432 | 2026-11-26 |
| [`e380m-shared-memory-2026-11-26`](bundles/e380m-shared-memory-2026-11-26/) | OMEGA-000000431 | 2026-11-26 |
