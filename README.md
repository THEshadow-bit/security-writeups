# Security Writeups

A record of smart contract security findings, written the way a real audit report is written: root cause, impact, working proof of concept, and a recommended fix.

Where a finding comes from a public training contest with a published answer key, I note that explicitly and link the official result — the goal is a verifiable track record, not just claims.

## Findings

| Date | Target | Severity | Summary |
|---|---|---|---|
| 2026-08 | [Soulmate (CodeHawks First Flight #9)](./findings/2024-02-soulmate-self-soulmate.md) | Medium | A user can become their own soulmate by calling `mintSoulmateToken()` twice, bypassing the two-party design and enabling solo airdrop farming |
| 2026-08 | [Stratax (CodeHawks First Flight #57)](./findings/2026-08-stratax-triage.md) | N/A — triage | Verified five automated High/Critical claims; four false positives (Chainlink-backed oracle, generic template matches), one real-but-low-severity Slither finding blocked by access controls |
## Process

Each finding follows the same discipline:

1. Static analysis pass (Slither / Aderyn) to triage candidate issues
2. Manual verification of every flagged pattern against actual exploitability — most static findings are noise; the point is filtering, not counting
3. A traced-through, function-by-function read of anything that looks structurally suspicious
4. A working Foundry proof of concept before a finding is written up — no PoC, no claim
5. A written report in Summary / Details / Impact / PoC / Recommendation format

## About

Independent security researcher working across web application bug bounty and smart contract auditing (Code4rena / Sherlock / CodeHawks).
