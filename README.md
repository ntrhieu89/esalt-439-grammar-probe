# esalt-439 — live-GitHub grammar probe (scratch repo)

Scratch artifact created by task **esalt-439** (eSalt board) to answer one question with GitHub's
own **server-side** workflow-file validator, rather than with `@actions/expressions` or the docs:

> Does GitHub accept the words `and` / `or` / `not` as operators in a job-level `if:` gate?

**Answer: no. GitHub refuses the whole file.** Observed 2026-12-09 against this repo, commit
`42893191d5e2346aa72bf2803b9a632ab3ad8347`, head `main`.

## Reproduce (one command, needs write access to this repo)

```sh
gh api -X POST repos/ntrhieu89/esalt-439-grammar-probe/actions/workflows/zz-grammar-probe.yml/dispatches -f ref=main
```

GitHub's response (verbatim, HTTP 422):

```
Invalid Argument - failed to parse workflow: (Line: 7, Col: 9): Unexpected symbol: 'and'. Located at position 29 within expression: github.event_name == 'push' and github.ref == 'refs/heads/main'
```

## Files

| File | Gate | GitHub's verdict |
|---|---|---|
| `zz-grammar-probe.yml` | `... == 'push' and ...` | refused — `Unexpected symbol: 'and'` (Line 7, Col 9) |
| `zz-grammar-probe-or.yml` | `... == 'push' or ...` | refused — `Unexpected symbol: 'or'` (Line 7, Col 9) |
| `zz-grammar-probe-not.yml` | `not ... == 'workflow_dispatch'` | refused — `Unrecognized named-value: 'not'` (Line 7, Col 9) |
| `zz-grammar-control.yml` | `... == 'push' && ...` | **accepted** — dispatch returned `204`, run recorded, job `skipped` |

The control is byte-identical to the probe except `&&` for `and`, in the same commit. That is what
makes "the probe is refused" a *verdict* and not silence.

## The four surfaces that showed it

1. `POST /repos/.../actions/workflows/<file>/dispatches` → `422` with the messages above (the
   positive control → `204`).
2. `GET /repos/.../actions/workflows` → the control is registered under its `name:`
   (`grammar control`); all three probes fall back to their **file path** as the name, i.e. GitHub
   never read the file's metadata.
3. `GET /repos/.../actions/runs` → each push produced a run named after the invalid **file path**
   with `conclusion=failure` and **0 jobs** — the file never runs.
4. The control's run: `conclusion=skipped`, its single job `skipped`, `steps=[]`, no runner. Nothing
   in this repo ever executed, so it cost no runner minutes.

A sibling valid workflow in the same commit is unaffected, so the refusal is per-file, not repo-wide.

## State of this repo

Archived on 2026-12-09 after the observation, so nothing here can be pushed to or re-run by
accident. Archiving does **not** suppress the validation: the reproduce command above still returns
the same `422 … Unexpected symbol: 'and'` (verified after archiving), so the evidence stays
re-runnable as-is. Nothing in this repo ever executed, so no runner minutes were used.

## Delete this artifact

```sh
gh repo delete ntrhieu89/esalt-439-grammar-probe --yes
```
