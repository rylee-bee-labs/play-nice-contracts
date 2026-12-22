# playnice — the agent-work orchestrator

> **Status:** Reference · the `playnice work / status / reconcile` orchestrator. Not needed to use Play-Nice: for that, see the floor and `playnice start / check / verify` in the README.

`tools/playnice/playnice.py` is a deterministic, stdlib-only **global agent-work entry**
point for repositories that adopt Play Nice contracts. It owns the full lifecycle of a
single unit of agent work:

```
REMOTE FRESHNESS → REPO REFRESH → CARRYOVER RECONCILE → CONTRACT GATE
→ WORK PERMIT → AGENT LAUNCH → POST-WORK VERIFY/RECONCILE → DURABLE HANDOFF
→ NEXT: nothing required
```

It is **tooling, not prompts**: every stage is a deterministic check or an explicit,
opt-in mutation. It fails closed when there is no adoption manifest and, when contracts
are enforced (`require-current`), on anything but `CURRENT`. It never fabricates
freshness. The executing agent is launched with a worker packet that inherits the
orchestrator's constraints and does its own `contractctl` worker attestation (two-layer
design).

`contractctl` remains the lower-level engine. `playnice` reuses it via import for
read/deterministic helpers and via subprocess for the commit/sync mutations. Consumers
need only an adoption manifest; where config is absent the tool behaves conservatively.

## Requirements

- Python 3.10+ (stdlib only; `git` on `$PATH`).
- An adoption manifest in the repo: `.contracts/adoption.yaml` or
  `.project/contracts/adoption.yaml` (checked in that order).
- Optional automation grants (see [Configuration](#configuration)).

## Commands

```
playnice work --repo <path> [options] <task>
playnice status --repo <path> [options]
playnice reconcile --repo <path> [options]
```

Options (all three commands, unless the row says `work`):

| Option | Meaning |
| --- | --- |
| `--repo <path>` | Repository to operate on (default: current directory). |
| `--config <path>` | Global config file (overrides `PLAY_NICE_CONFIG`, then `~/.config/play-nice/global.yaml`). |
| `--manifest <path>` | Explicit adoption manifest (skips discovery). |
| `--no-github` | Never call `gh`: no PR or issue is read or changed. |
| `--no-launch` | `work` only. Stop after the permit and the handoff; do not launch the agent. |
| `--agent <command>` | `work` only. Overrides `agent.command` from the config. |
| `--json` | One JSON object on stdout, in place of the human text. When `work` launches the agent, a `launching agent:` line and the agent's own output come first on stdout. |

### `work <task>`

Full lifecycle. With no adoption manifest: prints the UNKNOWN/absence state and exits
`2` (fail closed; let the human decide, never fabricate participation). With a
manifest, the sequence is:

1. **Remote freshness.** A deterministic check that asks the remote for the authoritative
   revision with `git ls-remote`. States: `CURRENT / BEHIND / DIVERGED / UNREACHABLE /
   UNKNOWN`.
   - Under `require-current` (from the manifest's `freshness` policy, or raised by the
     global config) anything but `CURRENT` stops here with exit `2`. The exception is
     a manifest that sets `require-current` and `update: automatic`: a `BEHIND` or
     `DIVERGED` pin is refreshed first, then checked again.
   - Under `pinned` the state is printed and recorded, and never blocks.
2. **Repo refresh.** A clean fast-forward when the default branch is `BEHIND`. Divergent
   or dirty repos are **preserved, never clobbered**: work goes on, and the state is
   recorded in the permit and the handoff.
3. **Carryover reconciliation.** Unfinished handoffs, open work-in-progress and leftover
   branches are surfaced with the exact vocabulary
   `DONE / MERGED / CLOSED / STILL_ACTIVE / DEFERRED / WAITING_FOR_HELP / UNKNOWN / BLOCKED`.
   Unsafe or uncertain carryover is preserved, never silently dropped, and does not block
   the new work. Once the agent has run, `NEXT:` names `BLOCKED` and `UNKNOWN` items.
4. **Contract gate.** Resolve the contract set for the task, read contracts, verify,
   attest, commit (via `contractctl`). The gate prints
   `session artifact written: <path>` (parsed from `commit` stdout). Gate failure =
   exit `2`.
5. **Work permit.** The gate commits to an auto-generated deterministic task-impact
   sentence per resolved contract, as a **machine-checkable permit floor**. The
   orchestrator then writes `work-permit.json` next to the manifest. The permit records
   `repository.status`, the resolved bundle, the source revision, and the commitment's
   status; the executing agent attests its own impact on top (two layers).
   The permit also carries the repo's definition of done: the commands in the
   `## Verify` section of its AGENTS.md (`verify.state` `DECLARED`, or `UNKNOWN`
   with the reason). Work prints `VERIFY: ...` and the worker prompt tells the
   agent to run those commands and show their output in VERIFIED. A missing
   section never blocks work.
6. **Agent launch** (unless `--no-launch`). Runs the configured
   `agent.command [agent.args...] <prompt>` with `cwd=<repo>` and a worker packet:
   - env `PLAY_NICE_LIBRARY` (library checkout used) and `PLAY_NICE_PERMIT` (permit
     path);
   - the prompt (the permit's facts, the instructions and the task) is the single
     appended argument; the agent is expected to run its own `contractctl` attestation
     against the inherited bundle.
   - If the agent exits non-zero: exit `3`, **no post-work reconcile** (agent's work
     preserved for human review).
7. **Post-work reconcile.** Under the permit from step 5, and only for the grants in the
   config, it merges ready PRs, closes issues that a merged PR resolves, and prunes merged
   branches. This step does not check the commitment again after the agent finishes; the
   standalone [`reconcile`](#reconcile) does, before its first mutation.
8. **Durable handoff.** Writes `.agent/HANDOFF.md` (or `.project/HANDOFF.md` when the
   repo uses `.project/`) per the handoff standard; a clean run ends with
   `NEXT: nothing required`.

### `status`

Read-only. Prints repository identity, adoption state, freshness, carryover, GitHub
availability, and (with a permit) the active permit. No manifest → `adoption:
not_configured`, `play_nice.status: UNKNOWN`, exit `0` (reporting is safe, mutation is not).
A path that is not a git repository exits `2`. `--json` emits a stable shape.

Each line starts with a shared status word (floor rule 8), then the exact
freshness, repository or carryover word below as the evidence:

| Line | Shared word ← exact word |
| --- | --- |
| `ADOPTION` | `not_configured` ← no manifest · `healthy` ← `CURRENT` · `stale` ← `BEHIND` · `needs_attention` ← `DIVERGED` · `unavailable` ← `UNREACHABLE` · `unknown` ← `UNKNOWN` |
| `WORK READINESS` | `healthy` ← ready · `blocked` ← blocked |
| `REPOSITORY` | `healthy` ← `CURRENT`, `AHEAD` · `stale` ← `BEHIND` · `needs_attention` ← `DIVERGED` · `warning` ← `DIRTY` · `not_configured` ← `NO_UPSTREAM`, `NO_REMOTE` · `unknown` ← `EMPTY_OR_UNKNOWN` |
| `CARRYOVER` | `complete` ← `RECONCILED` · `partial` ← `PARTIAL` |

In `--json`, `adoption`, `readiness.state`, `repository.state` and
`carryover.state` carry the shared word; `play_nice.status` and
`repository.status` keep the exact word. `playnice check` does the same per
check: `state` is `healthy`, `needs_attention`, `not_configured`,
`unavailable` or `unknown`.

The replaced values are still in the JSON as `legacy_adoption`,
`readiness.legacy_state` and `carryover.legacy_state`, and per check as
`legacy_state` (`worked`, `needs_fix` or `skipped`). They were due to go in
the release after 2.1.0, and 2.2.0 still has them. Don't build on them.

### `reconcile`

The cleanup stage of `work`, also available standalone. **Read-only without a permit**:
with no ACTIVE permit it lists the carryover, with the action each item needs, and exits
`4` without mutating.

With an ACTIVE permit it first revalidates the commitment live via
`contractctl session-status`; a stale one also exits `4` without mutating. Then, for each
grant in the config:

- **Ready PRs are merged**: not a draft, `mergeable=MERGEABLE`, `mergeStateStatus` (when
  GitHub gives one) `CLEAN` or `UNSTABLE`, no failing or pending check, and no review
  still required.
- **Issues are closed** when a merged PR says it closes, fixes or resolves them.
- **Merged branches are pruned**, local and remote: only when your local copy of the branch is
  already in the default branch, never one with an open PR. The remote copy is not checked, so
  commits pushed there from another checkout are deleted with it.

`reconcile` never moves the contract pin. `work` does that, in step 1.

If `gh` is unavailable, it prints `GITHUB STATE` with the reason, merges and closes
nothing, and never fakes absence of GitHub state.

## Freshness vocabulary (exact)

| State | Meaning |
| --- | --- |
| `CURRENT` | Authoritative remote revision matches the adopted pin. |
| `BEHIND` | Local/source revision is behind the authoritative remote; clean fast-forward available. |
| `DIVERGED` | Local/source and remote have diverged; requires human resolution, unless `work` is allowed to refresh the pin (step 1 above). |
| `UNREACHABLE` | The configured remote/ref cannot be reached; evidence says nothing about freshness. |
| `UNKNOWN` | No evidence (no adoption, no pin, no remote reachability proven). |

`UNKNOWN` and `UNREACHABLE` are never treated as current. `BEHIND`/`DIVERGED` stale an
existing commitment under `require-current` (fail closed) until re-resolved/attested.

## Carryover vocabulary (exact)

`DONE` · `MERGED` · `CLOSED` · `STILL_ACTIVE` · `DEFERRED` · `WAITING_FOR_HELP` ·
`UNKNOWN` · `BLOCKED`. Carryover discovery reads handoff files (`NEXT:` lines), commitment
files, branches, worktrees, and open PRs and issues; anything it cannot classify is
`UNKNOWN` and preserved.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | OK (including clean `status`/`reconcile` reporting and `NEXT: nothing required`). |
| `1` | Empty task, or an unexpected internal error. |
| `2` | Fail closed (missing adoption, contracts enforced and not `CURRENT`, gate failure), a config error, or a command-line usage error such as an unknown flag (argparse). |
| `3` | Agent failed (its work is preserved; no post-work reconcile ran). |
| `4` | `reconcile` stayed read-only: no ACTIVE permit, or a stale commitment. |

None of `WAITING_FOR_HELP`, `BLOCKED` or review-required changes the exit code. `NEXT:` names
`BLOCKED` carryover, and a PR waiting for review or CI when `merge_ready_pull_requests` is on.
Any other `WAITING_FOR_HELP` item shows only in the carryover list, so read that list too.

## Configuration

Explicit opt-in only. File: `~/.config/play-nice/global.yaml`, or
`PLAY_NICE_CONFIG`, or `--config`. The parser is a minimal deterministic YAML subset
(nested mappings + scalar lists, including inline `[a, b]`); unknown keys, enums, and
types fail loudly rather than being ignored.

```yaml
# a shorter copy of examples/global-playnice.yaml, which has every section
play_nice:
  freshness: require-current           # pinned | require-current (floor; manifests may strengthen)
github:
  merge_ready_pull_requests: true      # explicit grants; all three are off by default
  close_proven_resolved_issues: true
  remove_proven_merged_branches: true
  merge_method: merge                  # merge | squash | rebase
agent:
  command: opencode
  args: [run]
```

- **Automation requires BOTH** a grant here **AND** an ACTIVE permit. `reconcile` also
  revalidates the commitment (live `session-status`) immediately before mutations.
- Reading PRs and issues is on by default and uses your `gh` login. `--no-github`, or
  `inspect_pull_requests: false` and `inspect_issues: false`, turns it off.
- Some keys are accepted but nothing reads them yet: `github.inspect_ci`,
  `handoff.required`, `post.verify_command`, `post.create_pull_request`, `post.push`, and
  every `safety` key except `respect_required_reviews`.
- The freshness floor never overrides a manifest; it can only strengthen it.

## Library location

Resolution order: `PLAY_NICE_LIBRARY` env var → in-checkout probe (the repository's
own `contracts/` layout) → `~/.cache/play-nice/contracts` clone. The launched agent
inherits `PLAY_NICE_LIBRARY` so parent and worker use the identical bundle.

## Worker packet (inherited constraints)

The launched agent receives the orchestrator's constraints and must not weaken them:

- `INHERITED_CONTRACT_BUNDLE`: the SHA-256 of the resolved set (the permit's and
  artifact's `bundle_sha256`).
- `PLAY_NICE_SOURCE_REVISION`: the exact `source.revision` the orchestrator verified.
- `PARENT_CONTRACT_COMMITMENT`: the status of the orchestrator's commitment (`ACTIVE`).
- `VERIFY`: the commands from the `## Verify` section of the repo's AGENTS.md.

The agent does its own `contractctl` worker attestation on top: parent constraints may
be strengthened, never weakened.

## Determinism and hermetic testing

- No network at test time: local bare remotes (`tests/fakegh.py` scenario runner via
  `PLAY_NICE_GH` + `PLAY_NICE_FAKE_GH_SCENARIO`, `tests/fakeagent.py` launcher double,
  `tests/test_playnice.py`).
- `work-permit.json` and handoff content are deterministic for a given repo/remote
  state; `--json` output shape is stable.
- Test hygiene: tests pin `PLAY_NICE_CONFIG` to a nonexistent tmp path so no host
  config leaks in; `PLAY_NICE_GH` is always a real executable fixture path.