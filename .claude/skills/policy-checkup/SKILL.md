---
name: policy-checkup
description: Check a proposed action or text against every policy in this repo
---

Check this against our policies: $ARGUMENTS

1. Read every file in this repo whose name ends in -policy.md.
2. Compare the input to each policy.
3. Start the report with an overall verdict: Violates if anything violates a policy, otherwise Unclear if anything is unclear, otherwise Complies.
4. Report a table with: policy, result (Complies, Violates, or Unclear), and the exact line you relied on.
5. For each violation, suggest a rewrite of the input that would comply, citing the policy line that makes it compliant.
6. If no policy covers something, say so. Don't invent rules.
7. Don't edit any files.
