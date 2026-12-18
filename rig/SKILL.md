---
name: icm-template-rig
description: "Create and validate an ICM workspace from the command line with the icm-workspace-template PyPI CLI - icm new scaffolds a workspace, icm validate --strict checks its structure. Use when asked to 'create an ICM workspace from the CLI', 'validate this ICM workspace', 'install the icm template tool', or for a beginner-friendly ICM starter kit with numbered stages, CONTEXT.md contracts, output folders and review gates. RIG layer over stickwithfiddle-sys/interpretable-context-methodology-template."
---

# ICM Workspace Template (RIG layer over stickwithfiddle-sys/interpretable-context-methodology-template)

A beginner-friendly starter kit for filesystem-based AI agent workflows. The framing
upstream uses is a good one: **ICM is Trello meets Makefile meets agent prompts.** Each
numbered folder is a step in the workflow, each `CONTEXT.md` says what that step does,
and each `output/` folder is a human-reviewable handoff.

Unlike the other ICM repos here, this one ships a **CLI on PyPI**, so the workspace can
be created and validated from a terminal.

Upstream's code and templates are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/interpretable-context-methodology-template` (fork of `stickwithfiddle-sys/interpretable-context-methodology-template`, MIT)
- Upstream pinned: `cd914dd`
- PyPI package: `icm-workspace-template`
- Upstream CI: `.github/workflows/ci.yml` and `publish.yml`

## The commands

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install icm-workspace-template

# create a workspace
icm new my-first-icm-workspace --name "My First ICM Workspace"

# validate its structure
icm validate my-first-icm-workspace --strict
```

Then fill in `stages/00_intake/output/project-brief.md` and tell your coding agent:

```
Read AGENTS.md and CONTEXT.md, then run stages/00_intake.
Write only the declared outputs, run the Verify checks, and stop at the Review Gate.
```

That instruction is the contract in miniature: read the context, run the stage, write
only what the stage declares, run the checks, and **stop at the review gate** rather than
running on into the next stage.

## When to reach for it

- You want a workspace from a command line, not from an interview.
- You want the structure **validated** rather than eyeballed.
- You are new to ICM and want the numbered-stage shape with review gates.

## When not to

- The PyPI package is not what you want to depend on. Use the momentrix kit
  (`/icm-scaffold`), which is script-backed and already installed locally.
- You need a retrofit on a live repo. Use `/icm-retrofit`.
- You need an audit against a formal rule model. Use `/icm-kit-rig audit`.

## RIG gates (binding)

- **Gate-D.** Creating and validating a workspace is internal and needs no gate.
  Committing, pushing or deploying stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the workspace.** Keychain names only; never print or store raw keys.
  Source: `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of
  `icm validate --strict`, taken through a different path than the one that created the
  workspace. Source: `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **This is a PyPI dependency.** The estate's critical-tool-adoption doctrine applies:
  a third-party tool touching your files gets inspected, pinned to an exact version and
  run on a scratch folder first. Read it, do not trust `pip install` blindly.
- **`--strict` is the flag that matters.** Without it, validation is looser.
- **The Review Gate is a stop, not a suggestion.** "Write only the declared outputs"
  and "stop at the Review Gate" are the two clauses that keep a run from running away.
- **Create it, then fill it in.** `icm new` gives you the skeleton and a
  `project-brief.md` to write, not a finished workspace.
- **Do not confuse it with the other `icm` tools.** This one is a CLI on PyPI. The
  momentrix one is local shell scripts.

## Files

| Path | What it is |
|------|------------|
| `src/` | The CLI source |
| `templates/` | The workspace template it generates |
| `stages/00_intake/` | The intake stage, with its `CONTEXT.md` contract |
| `.github/workflows/publish.yml` | The PyPI publish workflow |
| `NOTICE` | Upstream attribution |
| `rig/SKILL.md` | This layer |

## Terms

- **ICM** — Interpretable Context Methodology. Folder structure as agent architecture.
- **Stage** — one numbered step with a `CONTEXT.md` contract and an `output/` folder.
- **Review Gate** — the point where the agent stops and a human decides.
- **Declared outputs** — the exact files a stage's contract says it may write.
- **Verify checks** — the checks a stage runs before it reports done.

## Limits

- Requires Python and a virtualenv. The other installed ICM tools need neither.
- The CLI validates structure. It cannot tell you the structure is right for your work.
- The template's stage set is one opinion; adapt it.
- The PyPI package is upstream's build. The fork carries the source; install from the
  pinned version you have reviewed.
- This layer documents and installs the tool. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the "Trello meets Makefile meets agent prompts" framing, the venv and
  pip install, `icm new`, `icm validate --strict`, the agent instruction that reads
  `AGENTS.md` and `CONTEXT.md`, writes only the declared outputs, runs the Verify checks
  and stops at the Review Gate
- `src/` — the CLI implementation
- `stages/00_intake/` — the intake stage contract
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance |
  <https://github.com/mrodgersjs-web/interpretable-context-methodology-template> at
  `cd914dd`; upstream
  <https://github.com/stickwithfiddle-sys/interpretable-context-methodology-template> at
  `cd914dd`; both MIT
