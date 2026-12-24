# Security Contribution: GHSA-hxmc-x8pg-x5v3

Summary of security contribution for the retro bounty associated with GHSA-hxmc-x8pg-x5v3 (`tari-project/tari-ootle`).

## Description
Identified that `LIVENESS_ANCHOR_LAG = NodeHeight(3)` violates HotStuff 3-chain commit semantics across dummy blocks, causing permanent canonical-chain validation causal deadlock and shard-group halt under standard $f < N/3$.

The fix was implemented upstream in `tari-project/tari-ootle`. This file records the contribution for the retro bounty.

Fixes #840

## Tari Payment Address

XTM:
12B8XawSt2nUbM6KcZCkNaGAgsA2ppunVEN1MCM64JAizGDieN7Rq7H35Pn8KKnTBsDwzdHWbvBm94WkDUKiNdUjB8g