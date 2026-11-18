---
name: prune-harness
description: Audit every emitted harness and profile combination of a metaharness consumer and report what to prune, covering skills, MCP servers, plugins, bindings, and duplicated instruction text. Use when asked to prune rules, remove duplicate or stale skills, or cut instruction bloat. Repo-local to metaharness; never expose it to agents.
---

# Prune Harness

Everything a consumer emits is declared, so prune the declarations and regenerate.
Never hand-edit generated files, and never remove an item without evidence it is
safe. This skill proposes; the user approves each removal.

## Input: the emission matrix

The consumer writes a matrix of every emitted combination (a target is one profile on
one harness). In the dotfiles consumer it is `agent-config/generated/matrix.json`,
git-ignored, so regenerate first (`mise run config`). Contract:

```
targets[]: id, profile, harness, skillRoot, skills[], plugins[], mcp[], roles[],
           outputs[], files[]: { path, bytes, sha }
```

`skill-roots.json` (committed) lists, per skill discovery directory, the union of
skills bound to it. Bindings live in the consumer's catalog: each skill, MCP server,
and plugin has `bind` (harnesses, profiles, targets, plus exclusions; exclusion wins;
unset means all). Read the catalog and targets files named by the matrix output, not
generated files, when proposing edits.

If the matrix is missing or older than the catalog, stop and regenerate. Do not
reconstruct it by hand.

## 1. Walk every target

Process targets one at a time, in matrix order. For each, run all checks below and
record findings under that target id. Then run the cross-target pass.

### Per-target checks

- **Overlapping skills.** Compare skill `description` text of the SKILL.md files in
  the target's `skills`. Report pairs that answer the same trigger. Keep the one
  with the clearer trigger.
- **Missing or unreadable skill.** A name in `skills` with no SKILL.md in any source.
- **Instruction bloat.** From the target's `files`, rank by `bytes`. Split each
  instruction file (CLAUDE.md, AGENTS.md, the `developer_instructions` value in
  config.toml, agent prompts) into paragraphs and hash them. Report paragraphs
  repeated within the target, with the bytes they cost.
- **Disabled-only MCP.** A server declared for the target whose `enabled` is false
  everywhere it appears. It costs a declaration and yields nothing.
- **Plugins or MCP on a harness that cannot use them.** For example, a Claude
  marketplace plugin bound to a Codex target.
- **Role weight.** Roles in `roles` whose instructions mostly restate the policy text.

### Cross-target checks

- **Dead bindings.** A catalog item that resolves to no target. This is usually a
  harness name with no target, a profile typo, or an exclusion that cancels the
  inclusion.
- **Unreachable skills.** A skill on disk in any configured source that appears in no
  target's `skills`. Also a skill linked into a discovery directory that no
  `skill-roots.json` entry lists.
- **Near-identical targets.** Targets with equal skills, MCP, and plugins on the same
  harness. Report which one could be a variant of the other.
- **Same rule in several instruction files.** Paragraph hashes shared across targets:
  candidates for the shared policy, or for deletion where the harness already
  enforces the rule (a hook, permission, launcher, or lint).
- **Binding simplification.** Skills listed target by target that a profile or
  harness binding would express more simply.

## 2. Classify each finding

Exactly one class per item:

- **Enforced** elsewhere: a hook, launcher, permission, or lint guarantees it. Remove the prose.
- **Duplicate**: same instruction in policy, role, skill, or another skill. Keep one copy at the narrowest scope that needs it.
- **Overlapping skill**: two skills share a trigger. Keep one.
- **Dead**: names a tool, path, flag, model, or workflow that no longer exists. Verify the absence first.
- **Vague**: cannot be checked from a transcript or diff. Rewrite as an observable rule or remove.
- **Compensating**: patches an older model's weakness. Needs a removal test.
- **Earned**: tied to a real incident, revert, or review finding. Keep, and record the reference.

Find the reason for any rule with `git log -S` and `git blame` on the declaring file.
No reason found means `unknown`, which is never a license to delete.

## 3. Test removals

For Compensating or uncertain items, replay 3 to 5 tasks the item governs without it:
a past transcript, a small fixture task, or the verifier role on a recent diff.
Remove only if behavior does not regress. A regression reclassifies the item as
Earned; record what it prevented. Never replay against the live GUI or shared
environments.

## 4. Report and mapping table

Report grouped by target id, then the cross-target section. Each row:

| Target | Check | Item | Evidence | Class | Proposed edit (file, binding or text change) |

Before any edit, show the user this mapping table and wait for approval:

| Old item | Action (removed, merged, rewritten, narrowed, moved) | New location or `none` | Targets affected | Evidence |

A change that removes rules, skills, or behavior without this table is incomplete.
Prefer narrowing a binding over deleting an item that one target still needs.

## 5. Apply (only after approval)

- Edit the declarations (catalog, targets, policy, roles), never generated files.
- Regenerate, then run the consumer's config check and tests.
- Diff the matrix before and after: the only changes should be the approved rows.
- One commit per concern: rules, skills, scope or binding changes.
- Keep a one-line reason beside every surviving rule so the next prune is cheap.

## Do not

- Prune an Earned rule because it looks old.
- Add new rules in the same change; pruning and growth are separate reviews.
- Remove a skill another skill or profile lists as required.
- Edit generated output or the matrix.
