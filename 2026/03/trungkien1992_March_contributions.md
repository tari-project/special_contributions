Summary of my security contribution for the retro bounty associated with GHSA-r9cm-gr2m-vvvx.

The report identified that uncapped and unpriced non-function WASM exports cause $O(\text{exports})$ unmetered CPU amplification at zero fee and per-call `Instance::clone()` overhead in `tari-ootle`.

The fix was implemented separately by @sdbondi in tari-project/tari-ootle#4425. This PR records the contribution for the retro bounty.

Fixes #842

Tari payment address

XTM:
12B8XawSt2nUbM6KcZCkNaGAgsA2ppunVEN1MCM64JAizGDieN7Rq7H35Pn8KKnTBsDwzdHWbvBm94WkDUKiNdUjB8g