# <One-line title describing the exploit, not just the bug class>

**Target:** [<contract/protocol name>](<repo link>)
**Severity:** <Critical / High / Medium / Low>
**Category:** <e.g. Access Control / Reentrancy / Business Logic / Oracle Manipulation>

> <If from a training contest: independent-discovery note + link to official result for verification. Delete this blockquote entirely for real/live findings.>

---

## Summary

<2-3 sentences: what's broken, how it's triggered, what it lets an attacker do. This is the only part most readers will skim — make it stand alone.>

## Vulnerability Details

```solidity
<the exact vulnerable code, trimmed to what's relevant>
```

<Walk through the exact mechanism step by step, the way you'd trace it manually — not "there's a reentrancy issue" but which state changes after which external call, with line-level specificity.>

## Impact

<Concrete, not generic. What can be stolen/broken/bypassed, under what conditions, and roughly how severe in real terms — dollar-equivalent, percentage of funds, or a clear description of the broken invariant. If severity is debatable, say so and give your reasoning.>

## Proof of Concept

```solidity
<a passing Foundry test proving the exploit>
```

```
<the actual test output/trace>
```

## Recommended Mitigation

```solidity
<a concrete code-level fix, not just a description of what to do>
```

<Optional: one line on any tradeoff the fix introduces.>
