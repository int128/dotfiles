---
name: create-pr
description: Use when creating a pull request
---

- Create a draft pull request.
- If the user session is in Japanese, write a pull request in Japanese. Otherwise, write it in English.

Here is the body template:

```markdown
## Issue
(optional section)

- https://github.com/owner/repo/issues/number

## Why
Describe the intention why this change is needed.

## How
Describe the summary of change in short.
Do not write the details of the diff, because a reviewer should understand it from the diff.

## Impact
(optional section)
If the change will affect some impact, describe the impact.

## When
(optional section)
If the change will be merged when some condition meets, describe the condition.
```
