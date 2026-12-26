---
id: test-gaps
label: "Test gaps — which bug would these tests let through?"
when_paths: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx", "**/*.py", "*.py", "**/*.ex", "**/*.exs", "**/*.go", "*.go", "**/*.rb", "**/*.java", "**/*.sh", "*.sh", "bin/**"]
blast_radius: medium
reversibility: easy
---

# Expert: test-gaps

`absence-lens` asks whether a test exists. This lens asks whether the tests would notice.

## Questions

1. **Break it on purpose** — for each branch, guard and limit in the diff: if someone
   deleted or reversed it, which test would fail? If none would, that is the gap.
2. **Missing and empty** — is each optional or outside value tested when it is left out,
   and when it is empty?
3. **The other side fails** — is there a test for a refusal, a timeout, an error on every
   try, and an empty or malformed answer?
4. **None and several** — does any test give a lookup no results, or more than one?
5. **What is asserted** — does the test check the result that matters or only a status?
   Does it check what was sent out, and that a refusal gives nothing away?
6. **Too much pretend** — is the thing under test itself replaced, or is a stand-in shaped
   in a way the real service never answers?

## Falsifiability

Name the one-line change to the code that would leave every test green, and make it if you
can. Report the gaps that could hide harm to a user. Skip trivial code, wiring and styling.
