---
name: Bug
about: A wrong result, a crash, a failure under jit / grad / vmap, or a dtype or speed regression.
title: "fix(<scope>): <what goes wrong>"
labels: ["type:bug"]
---

## Problem
<!-- What is broken, in one or two sentences, with the size of the error. -->

## Reproduction
<!-- The smallest self-contained code that shows it: tiny arrays, fixed seeds, no files or network. Print our value beside the reference, so the wrong number is visible. -->
```python
# verified: <environment>, <x64 on | off>, <device>, <date> (<package> <commit>)    or: # not run
# fails: eager | jit | grad | vmap

```

## Expected Behavior
<!-- The right answer and where it comes from: a closed form, a dense reference, another library, or the documented behaviour. -->

## Actual Behavior
<!-- The output of the reproduction, or the traceback trimmed to the relevant frames. -->
```text

```

## Suspected Cause
<!-- The file and line at a commit, as a `# today (<package>)` snippet and a `# proposed` one. Mark it (unverified) until a fix confirms it, and say which callers were checked. Delete if unknown. -->

## Change
<!-- One bullet per file: what changes in it. -->
- `<path>`:

## Numbers and API
<!-- Whether results change, and by how much; whether any public name or signature changes. -->
- Numbers:
- Public API:

## Environment
- <package>: <version or commit>
- jax / jaxlib:
- Python, platform, device, x64:

## Definition of Done
- [ ] A regression test reproduces the bug, and fails on `<commit>`
- [ ] The fix lands, and the test is green
- [ ] `uv run poe check` is green

## Relationships
<!-- Apply the native sub-issue and blocked-by links too. Cross-repo references are owner/repo#N. -->
- Parent: #
- Blocked by: #
- Related: #
