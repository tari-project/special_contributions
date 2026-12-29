# Security Contribution Report: GHSA-xj3g-j4c3-75f8

This document records the security contribution and vulnerability report regarding `tari-ootle` sub-quorum 2-of-5 `ValidatorOracleConfigFollower` allowing `<= f` Byzantine validators to replace MainNet indexer committees, along with the analysis of system isolation and interoperability for `ValidatorSetDiverged`.

Fixes #844

Tari payment address

XTM:
12B8XawSt2nUbM6KcZCkNaGAgsA2ppunVEN1MCM64JAizGDieN7Rq7H35Pn8KKnTBsDwzdHWbvBm94WkDUKiNdUjB8g