---
name: Refactor
about: Change how the code is built without changing what it computes, such as a move, a rename, a removal, or a duplicate replaced by an upstream name.
title: "refactor(<scope>): <what the code becomes>"
labels: ["type:refactor"]
---

## Why
<!-- What is duplicated, misplaced or in the way, in two or three sentences. Name the upstream symbol and the version it moves onto. -->

## What changes
<!-- One bullet per name or file: what is removed, moved or renamed, and where it goes. -->
-

## What stays the same
<!-- The results, public names and behaviour that must not change. For a removed name, say how its old import fails (an ImportError naming the new home). -->

## Acceptance
<!-- The checks that prove it: the tests that pass, a grep that finds nothing, a result that is equal bit for bit. -->
- [ ]
- [ ] `uv run poe check` is green

## Relationships
<!-- Apply the native sub-issue and blocked-by links too. Cross-repo references are owner/repo#N. -->
- Parent: #
- Blocked by: #
- Related: #
