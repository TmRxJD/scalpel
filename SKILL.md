---
name: scalpel
description: Use when replacing, rewriting, migrating or retiring any functionality, before calling that work complete, even if nobody asked for cleanup. Also when asked to remove dead code, fallbacks, duplicates or compatibility layers.
---

# Scalpel

The repository represents what the system is, not everything it has been. Current requirements are authoritative; existing code is evidence, not authority. Version control keeps the history. Complexity nothing justifies is a defect even when every test passes.

**A replacement is not done until everything it supersedes has a disposition.** Keeping code is a decision you justify, never the default.

## Steps

1. **Detect.** List what the change makes unreachable, redundant or superseded: the old implementation, its helpers, constants, flags, config, tests and docs, plus fallbacks, compatibility layers, duplicate logic and abandoned abstractions around it.
2. **Investigate.** Search every name for call sites, then what a call-site search misses: strings in config, reflection or dynamic lookup, registries and routes, public exports, stored data and file formats, consumers outside the repository. Read the requirements.
3. **Justify.** Two reasons keep an item: a current requirement demands it (cite it), or a dependency you could not verify (say what would verify it). "Might be needed", "safer", "a test covers it" and "an earlier session decided it" are not reasons. A test that only exercises superseded code goes with it.
4. **Excise.** Delete the item with its scaffolding. Nothing takes its place: no wrapper, flag, alias, shim or commented-out copy. A public name that must stay is not a reason to keep the old body behind it: point the name at the replacement and delete the old body. If the requirements leave open whether its callers should get the new behaviour, ask; do not leave the two paths diverging in silence.
5. **Verify.** Run the tests, read the diff, search that removed names have no references left, and confirm required behaviour holds. If you cannot run something, say so.

"Not safe to delete" is a valid result. Report it with the evidence.

## Fallbacks

No silent fallbacks. A fallback exists only when a requirement asks for one, and it announces what failed and which path ran. Superseded code is deleted, never kept as the fallback.

## Limits

- Absence from your context proves nothing. Code a summary or handoff does not mention is not obsolete until the code and requirements show it.
- Delete what your change supersedes, or what you were asked to clean. Report other candidates.
- Ask before deleting anything version control cannot restore.

## Report

End with one line per superseded item: `item: removed` / `item: kept, required by <requirement>` / `item: kept, unverified <dependency>`. If there is none, write "Nothing superseded."
