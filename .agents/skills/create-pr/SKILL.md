---
name: create-pr
description: Use when creating a pull request
---

- Create a draft pull request.
- If the user session is in Japanese, write a pull request in Japanese. Otherwise, write it in English.

Here is the body template:

```markdown
## Issue
Optional.

- https://github.com/owner/repo/issues/number

## Problem
Describe the intention why this change is needed.

## Solution
Describe the summary of change in short.
Do not write the details of the diff, because a reviewer should understand it from the diff.

## Impact
Optional.
If the change will affect some impact, describe the impact.

## Ready
Optional.
If the change will be merged when some condition meets, describe the condition.
```
