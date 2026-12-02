# Special Contributions

> [!CAUTION]
> **Security notice.** From 2026-10-14 to 2026-11-19, `main` contained prova de conceito de segurança e payload de validação that ran when the folder was opened in VS Code or Cursor. If you cloned or pulled this repository in that window and opened it in one of those editors, treat the machine as compromised. See [#687](https://github.com/tari-project/special_contributions/issues/687) for how to check and what to do.

This repository rewards contributions that the normal bounty process cannot track: work that involves no code, or code that was merged somewhere the bounty scanner does not watch. Examples are vulnerability reports without a fix, community moderation, documentation, and onboarding.

The full process is on the wiki: https://wiki.tari.com/processes:bounties

## How it works

1. **A maintainer opens an issue here**, on request from a Core Contributor or the council. The issue describes the contribution and what "done" looks like.
2. **The maintainer applies a sizing label** (`bounty-S`, `bounty-M`, `bounty-L` or `bounty-XL`). The bounty scanner only tracks issues that carry one of these labels, and only maintainers can apply them.
3. **The contributor opens a pull request** following the pattern of earlier merged PRs, with `Fixes #XXX` in the description and their XTM payout address on its own line.
4. **A maintainer merges the PR.** The bounty is queued for payout and the administrator runs a payout batch, usually within a week or two.

## Formalized Bounty Process & Guidelines

To ensure fairness, transparency, and predictability, the bounty program operates under standardized sizing tiers, labeling conventions, and budget boundaries:

### 1. Sizing and Effort Expectations
Every tracked bounty issue must be assigned one of the four standardized sizing labels by a maintainer:
- **`bounty-S` (Small):** Minor documentation updates, small community moderation tasks, light onboarding support, or minor vulnerability reports/feedback requiring minimal remediation or review effort.
- **`bounty-M` (Medium):** Moderate documentation suites, substantial vulnerability disclosures without immediate code fixes, community leadership initiatives, or comprehensive onboarding guides.
- **`bounty-L` (Large):** Major security advisory discoveries, extensive documentation and ecosystem guides, sustained heavy community moderation over significant periods, or strategic special contributions.
- **`bounty-XL` (Extra Large):** Critical vulnerability reports preventing major protocol or ecosystem exploits, foundational ecosystem contributions outside standard repositories, or monumental community coordination efforts.

### 2. Budgetary Guidelines
- **Tier Limits:** Payout pools are managed dynamically per council review and budgetary allocation. Individual bounties correspond to their sizing label (`S`, `M`, `L`, `XL`), adhering to predefined XTM reward caps established for each tier by the Core Contributors and council.
- **Batch Processing:** Payouts are bundled and audited prior to release batches. Administrators verify that all requirements (valid XTM payout address, linked issue with correct sizing label, and maintainer approval/merge) are met before disbursement.

### 3. Labeling and Hygiene
- Issues and PRs without valid sizing labels or those created without prior maintainer invitation are automatically excluded from automated bounty scanner tracking.
- Retro bounties must explicitly carry the `retro-bounty` label in conjunction with a valid sizing label (`bounty-S`, `bounty-M`, `bounty-L`, or `bounty-XL`).

## Do not file here unless invited

**Do not open issues or pull requests in this repository unless a maintainer has asked you to.** Unlabeled issues and unsolicited pull requests are not tracked by the bounty system and will not be paid. Issues here are created by maintainers only.

If you believe past work deserves a retro bounty, ask a maintainer or Core Contributor in the community channels. They can request an issue here, or, for a pull request already merged in a repository on the bounty board, apply the `retro-bounty` label plus a sizing label directly to that PR.

## Payout address

Put your XTM address in the PR description. If none is found when the PR merges, the bounty bot posts a comment on the PR asking for one. Only an address posted from the PR author's own GitHub account is accepted.