# dsh-lane-fixture

A disposable, deliberately public test fixture for the **experimental external runtime lane**
defined in yamamon-lab `docs/adr/0008-meta-harness-layer-and-experimental-runtime-lane.md`.

## Why this repository is public

The lane runs a third-party coding harness (DeepSeek Harness) against a working directory.
Anything in that directory may be sent to an external model API. Rather than reason about
whether some private content is safe to expose, this repository removes the question: every
file here is synthetic, written for this test, and safe to publish.

**It contains no real skills, no proprietary content, no credentials, and no data of any kind
about its author's other work.** The `skills/` entries below are structural mimics — they
reproduce the *shape* of real skill files (frontmatter keys, tool-name conventions, language
mix) without reproducing their content.

## What is being observed

| Fixture | Question it is meant to answer |
|---|---|
| `plain-baseline` | Does skill discovery work at all, with only the two universally required frontmatter fields? |
| `extra-frontmatter-fields` | Are unrecognised frontmatter keys tolerated, dropped, or fatal? |
| `cc-tool-names-in-body` | Do prose instructions naming Claude Code tools remain executable on a different harness? |
| `allowed-tools-inline` | Is an inline allow-list honoured, ignored, or rejected? |
| `tools-yaml-list` | Same declaration in YAML list form — does the parser accept both? |
| `other-harness-vocabulary` | What happens to an allow-list naming a *foreign* harness's tools? |
| `japanese-body-tool-phrase` | Do Japanese-language tool instructions behave the same as English ones? |
| `user-invocable-command` | Does a user-invocable skill surface as a slash command? |

`fixture-data.txt` holds a single marker string so a run can demonstrate that a file was
actually read.

## Lifecycle

This repository is **expected to be deleted**. It is enumerated in the retirement deletion list
of the ADR above. If you have found it and it still exists, it is either an active experiment or
a leftover — in both cases it carries no value to anyone else.

## Licence

MIT. See `LICENSE`.
