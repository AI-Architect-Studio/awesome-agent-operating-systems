# Paperclip promotion gate — opened 2026-12-08

**Status: OPEN. Nothing installed, no credential bound, no service started.**
Supersedes nothing. [control-plane-decision.md](control-plane-decision.md) (2026-07-18) remains the
operative decision: Hermes Kanban is the task-control substrate, Paperclip is `not-integrated` with
`executionAuthority: false`. This document replaces the *reason* for the hold, because the reason
expired, and it defines what would have to be true before a pilot that holds a credential starts.
Localhost is the first location, not the last resort.

## 1. What changed since the 2026-07-18 hold

The July hold named one specific privileged blocker:

> `paperclipai@2026.707.0 -> @paperclipai/adapter-cursor-cloud -> @cursor/sdk@1.0.23 ->
> @connectrpc/connect-node@1.7.0 -> undici@5.29.0` (high, GHSA-vxpw-j846-p89q).

A clean-consumer install of today's release, `paperclipai@2026.1207.0`, no longer contains that chain:

```text
@paperclipai/adapter-cursor-cloud@2026.1207.0
└─ @cursor/sdk@1.5.5          (no @connectrpc/connect-node, no undici@5.x)
```

The production tree now resolves `undici@6.29.2` (via `discord.js`), `undici@7.30.5` (via
`@ai-sdk/provider-utils`) and `undici@8.14.1` (via `jsdom`). **The July blocker is cleared.**

## 2. What replaced it — measured today

Method: empty directory, `npm init -y`, `npm install --ignore-scripts --save-exact
paperclipai@2026.1207.0`, then `npm audit --omit=dev --json`. Node 24.22.1, which satisfies the
package's `engines: node >= 24.11.0`.

| | count |
|---|---|
| critical | 0 |
| high | 5 |
| moderate | 3 |

The five highs are all transitive, none direct:

| package | via | note |
|---|---|---|
| `@vercel/connect` | `@vercel/oidc` | reached through `@vercel/cli-config` |
| `@vercel/oidc` | `@vercel/cli-config` | same chain |
| `@vercel/cli-config` | `zod` | same chain |
| `zod` | memory exhaustion on oversized constrained collections | `<4.6.6` |
| `@paperclipai/server` | `@vercel/connect`, `svix` | aggregate, not a separate defect |

Moderates: `svix` (via `uuid`) and `uuid` (buffer bounds in v3/v5/v6 when `buf` is supplied).

`npm audit` proposes `fixAvailable: paperclipai@2026.831.1`, which is an **older** version than the
one installed. That is a downgrade suggestion, not a fix, and must not be applied. The highs have to
be triaged one at a time, or accepted in writing with an exploitability argument, or waited out
upstream.

**GitHub issue [#9794](https://github.com/paperclipai/paperclip/issues/9794) is still open, with no
reply, as of 2026-12-08.** It documents the *original* Cursor Cloud chain, which is now gone, so the
issue is stale rather than unresolved. That matters for the record: it can no longer be cited as the
reason for the hold.

### Why this matters to the gate

The 2026-07-18 document treated "one high reachable from a required but unused adapter" as a hard
block on credentialed adoption. Applying the same standard today yields a different verdict: the
remaining highs are in the Vercel CLI/ODC config path, not in the agent execution path, and none is
critical. A gate that blocks on them blocks forever on a dependency the project does not control.
So the gate below changes shape: **no unreviewed high in an adapter we actually enable**, plus a
written triage for everything else. Stating the rule before measuring, rather than bending it after,
is the point.

## 3. What has not changed

These are why Paperclip is still not a task SSOT, and none of them is affected by a release:

1. **Hermes Kanban already covers the task primitives.** Idempotent creation, atomic claim rejection,
   parent-gated dependency release, heartbeats, structured completion, recovery. All proven in
   [the 2026-07-18 benchmark](../reports/hermes-kanban-paperclip-benchmark-2026-07-18.json).
2. **Double scheduling.** Paperclip heartbeats, Hermes cron and the Starlight queue can all wake the
   same logical worker. Exactly one scheduler per workflow, or the estate gains a race it cannot see.
3. **Credential blast radius.** Paperclip injects decrypted secrets into agent processes; any bound
   agent can read them. That is the largest trusted computing base in the estate if it is adopted.
4. **Competing state.** Paperclip issues, GitHub issues, session todos and the swarm bus can drift.
   Git/GitHub stays delivery truth; the swarm bus stays routing truth.
5. **Worktree and storage fan-out.** Supported, and wrong on a 32 GiB laptop in BOUNDED mode.

## 4. What the current release adds

`2026.1207.0` (published 2026-12-07, 465 commits) is materially different from the July package:

- **Headless operation.** The package installs a second command, `pc`, and a `paperclipai/sdk`
  export. `pc up` starts a local server with embedded Postgres, a default company and a `general`
  channel, bound to loopback in `local_trusted` mode.
- **Channels and claimable queues.** Timed leases (300 s default, 3 attempts before blocked),
  compare-and-swap labels, versioned result schemas (`git-commit@1`, `pull-request@1`,
  `test-report@1`, `finding@1`), batch task graphs, ask/confirm/approve/reject, long-poll and SSE.
- **Adapters.** OpenCode (no longer runs npm at startup), Google Antigravity, Codex, Claude Code,
  Hermes, Cursor, Gemini CLI, Grok, Copilot, HTTP webhook, arbitrary process.
- **Mobile parity** for the board.

The headless API is the part that changes the integration story: an estate that already owns a
dispatcher can drive a board without adopting the UI or the heartbeat model first. That is the
narrow path this gate opens, and the reason it is worth re-opening at all.

## 5. Gates that must pass before any instance beyond a credential-free localhost smoke

Localhost is the native shape, not a concession: `pc up` binds `127.0.0.1` in `local_trusted` mode by
default, and the July smoke already proved it starts there. These gates bind the moment an instance
holds a credential or a real workflow, whichever host it is on.

Each gate is binary and cites its own evidence. A gate that is not measured is not passed.

| # | Gate | Pass condition | Evidence to record |
|---|---|---|---|
| **G1** | Package integrity | Packed tarball SHA-512 matches the registry; install reproducible in a clean cache | tarball hash + `npm ls --all` digest |
| **G2** | Audit scope | Zero critical; zero high reachable from an adapter the pilot enables; every remaining high triaged in writing with an exploitability argument | audit JSON + triage table |
| **G3** | Secrets | Pre-hardened data directory; `PAPERCLIP_SECRETS_STRICT_MODE=true`; one-purpose credentials; no provider key persisted in the container | ACL listing + secret refs (names only) |
| **G4** | Scheduler | Exactly one owner per workflow; Paperclip heartbeats disabled for every existing job; no routine overlaps Hermes cron or the swarm bus | routine list vs `crontab`/Hermes cron |
| **G5** | Exposure | Private network only (tailnet or loopback-over-SSH). No public ingress without a separate authenticated-deployment threat review | listening sockets + firewall rule |
| **G6** | Rollback | Embedded Postgres backup and restore proven on a scratch copy; instance removable in one command; no state outside the data directory | restore transcript |
| **G7** | Value | A governance-only experiment that Hermes cannot already do, measured against the current flow | experiment receipt, section 6 |

G2 is the only gate this document has partially measured (section 2). G1, G3–G6 are unstarted.
G7 cannot start until G1–G6 pass, because the experiment is the expensive part and the gates are
cheap.

## 6. The experiment, if the gates pass

**Scope:** one governance-only company. One goal, two agents, one approval card, one budget, one cost
rollup. **No autonomous heartbeat. No repository access. No production credential. No external
send.** The only work assigned is a record-keeping task whose output is a document.

**Duration:** one week, or until the fourth operator session, whichever is longer. A first session is
novelty; the fourth is habit.

**Measured against:** the same governance action performed today through Hermes Kanban + the Queen
board + `COORDINATION.md`.

| Measure | How |
|---|---|
| Operator actions to answer "what is stuck and why" | count clicks/commands on both paths, same question |
| Duplicate state | tasks present in both systems after a week, reconciled or not |
| Recovery | kill the instance mid-task; time to a correct board state |
| Cost accuracy | Paperclip rollup vs provider-side usage for the same window |
| Evidence clarity | can a second person read the board and state what shipped, without asking |

**Stop condition:** any of — a secret appears in a transcript or export; the board disagrees with
Git delivery evidence in a way that cannot be reconciled; the operator UI costs more attention than
the chat it replaced; the instance cannot be restored from backup.

## 7. What would make us abandon it

Written now, while it is cheap to be honest:

- The remaining highs sit in a dependency the project does not control and there is no upstream
  movement after a further 90 days.
- Hermes Kanban gains the organizational layer (approvals, per-agent budgets) at a fraction of the
  trusted computing base.
- The value experiment shows no measurable operator saving.
- Any credential incident attributable to adapter secret injection.

## 8. Where it runs, and why

The server location and the agent location are different questions, and only one of them costs
anything. Paperclip executes Codex, Claude, OpenCode or Hermes as subprocesses on its own host, so the
server has to sit where the CLI logins already are. That is this machine, not a rented box.

| Phase | What runs where | Why |
|---|---|---|
| **1. Trial, now** | Paperclip + embedded Postgres on loopback, `local_trusted`, no credential beyond a CLI already signed in | `pc up` binds `127.0.0.1` by default. Full loop works without moving a secret or opening a port. |
| **2. Always-on, only if phase 1 wins** | The same stack on one VPS, private network, Docker | A board that answers at 3am needs a host that stays up. It only means anything if the agent CLIs and their logins also live on that VPS, which is a separate decision with its own blast radius. A board with no signed-in runtime is a dashboard over nothing. |
| **3. Read mirror, optional** | Cloudflare Pages + Access over a static export | Look at the board from a phone. No database, no heartbeat, no agent execution. |

Rejected on measurement, not taste:

- **Cloudflare Workers/Containers for the server.** A persistent database, long-lived heartbeat loops
  and git worktrees are the three things that runtime is designed to avoid.
- **A second scheduler.** A local Paperclip with heartbeats on, beside Hermes cron and the swarm bus,
  yields three writers and a board that disagrees with itself. Heartbeats stay off until phase 2 is
  explicitly chosen.

**Cost at phase 1, measured on this machine 2026-12-08:** 5.54 GiB free of 31.43, 82% load,
`pp preflight --workload interactive` = `ALLOW`, projected 6489 MB against a 4096 MB floor,
`limit: 1 parallel`, `swarms: pause-new-swarms`. That is one agent at a time, which is enough for the
experiment in section 6 and not enough for a fleet. Port 3100 is free.

## Evidence

- Clean-consumer audit, 2026-12-08, `paperclipai@2026.1207.0`: 0 critical / 5 high / 3 moderate, all
  transitive (method in section 2).
- Release `v2026.1207.0`, published 2026-12-08T00:27Z, via the GitHub releases API.
- `paperclipai` npm `engines.node = >=24.11.0`; host Node 24.22.1.
- GitHub issue #9794: state `open`, 0 comments, checked 2026-12-08T12:00Z.
- Prior gate: [paperclip-hermes-assessment.md](paperclip-hermes-assessment.md),
  [control-plane-decision.md](control-plane-decision.md), receipts under `../reports/`.
