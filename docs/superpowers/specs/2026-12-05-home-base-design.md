# Home Base design

Date: 2026-12-05
Status: draft for review

Home Base, invoked as `/home-base`, replaces the `project-artifact` skill. It is a live home page for a project, and a status report is only part of it. One page pulls together the project's pull requests, reviews and CI, its beads tasks, its specs and plans, and what the agents are doing now. It also holds the things only a person or an agent knows: success criteria, risks, what is waiting on whom.

The page stays current without anyone asking for a refresh. It tells each viewer what changed since they last looked, takes feedback through comments, fits itself to the project it describes, and changes its own shape as the project changes, with the owner approving each change. A small hosted server and a CLI, both published as the `homebase` package, feed it.

## Why

`project-artifact` produces a snapshot. Its data is baked into the HTML, a refresh means Claude hand-edits that HTML, and nothing triggers a refresh except a person asking. On 2026-12-05 the first page it built for ai-review-bot said nothing about the 17 unresolved review threads on its lead PR, because nothing in the skill required reading them, and it began aging the moment it was published.

The Artifact tool now offers runtime capabilities (`db`, `mcp`, `comments`, `sample`, `room`) that the old skill never uses. They make a live page possible.

## Goals

1. A page that is current to within 30 seconds of the source with no Claude session running.
2. A page that updates in well under a second when a session or hook signals a change.
3. A page whose structure comes from a per-project profile, not a fixed tab catalog.
4. A profile that changes over time from usage and feedback, with the agent proposing the changes.
5. A verification step that looks at the rendered page before every publish.
6. A page that still shows useful content to a viewer who has no live access.

## Non-goals

- Replacing GitHub, beads or any tracker. Home Base reads them.
- Real-time collaboration between viewers (`room`). Not needed for status.
- A hosted multi-tenant product. One owner runs one server; teammates are viewers.
- Pushing data from the server to the page. The page cannot receive pushes (see Constraints).

## Anti-goals

- A page that looks live but is silently stale. Every number carries its age, and a dead server shows as dead.
- A page that needs a Claude session to render. The shell must work from a stored snapshot.
- Secrets in the page or the artifact database.

## Constraints

Each fact below was measured on 2026-12-05 unless marked as from documentation.

| Fact | Evidence |
|---|---|
| A page cannot call an outside host. Fetch, XHR and WebSocket are blocked by the page's CSP. | Artifact tool documentation |
| A `db` write by a session reaches an open page in about 55 ms. | Measured: write committed 07:09:16.657Z, page received it at 16.712Z |
| A page can poll a custom hosted connector through `mcp.watchTool`. The server replied in tens of milliseconds. | Measured against a throwaway Vercel server |
| `refetchInterval` is clamped to a floor of about 30 seconds. | Measured: asked for 5 s, polls arrived 30.9 s apart |
| A fresh `callTool` with `cache: false` is not held to the floor. | Measured: a click answered immediately, 4 s after a poll |
| The first call to a connector needs the viewer to allow it on the page. | Measured: calls hung until the Permissions panel was set to Always Allow |
| `write_db` is an action of the Artifact tool, so only an interactive Claude session can write the artifact database. | Tool documentation. Headless `claude -p` has no Artifact tool. |
| agent-browser cannot sign in to claude.ai (Cloudflare and Google block it), so it can check a local HTML file but not the published page. | Observed |
| The routines API refused this session's token (`oauth_scope_insufficient`), so scheduled cloud agents were not tested. | Observed |

Not verified: what a viewer without capabilities sees, whether a scheduled cloud agent can write `db`, and how a second teammate experiences the connector setup.

## Approaches

### 1. Hosted server as the source of truth (chosen)

A small server holds the cache and the source adapters. Pages read it through a custom connector. A session writes a `db` ping so open pages re-fetch at once. The page stays current while nobody is watching, at the cost of one extra setup step per viewer.

### 2. No server, sessions write everything to `db`

Updates are instant and nothing is hosted, but the page is only as fresh as the last session that wrote. CI turning red overnight goes unseen. Approach 1 contains this one: the ping is this mechanism, and the last session-written snapshot is the fallback when the server is down.

### 3. Local MCP server on the owner's Mac

This works only when the page is opened in the Claude desktop app. The owner chose hosted instead.

## Design

### Parts

| Part | Where it lives | Job |
|---|---|---|
| `/home-base` skill | `agent-skills/skills/home-base` | Interviews for the profile, generates the shell, publishes, verifies, writes pings, reads usage and proposes profile changes |
| `homebase` package | its own repo, scaffolded with spinup-ts, published to npm | A CLI plus the server it deploys |
| Server | Vercel, one deployment per owner | MCP endpoint, GitHub webhook ingest, cache |
| Page shell | generated HTML in the Artifact | Renders a project model, shows ages, falls back to a snapshot |

### The project model

One JSON document per project, `schema` versioned. It holds the workstreams (id, title, owner, status, links, per-source facts), next steps, risks, a change log, and `asOf` per source. The server stores it; the skill never edits HTML to change data.

**Derived and authored fields.** The model has two kinds of content. Derived fields come from sources: the server turns GitHub facts into workstreams using mapping rules in the profile (branch prefix, title pattern, label), and computes status and rule-based next steps such as "PR 180 has changes requested". Authored fields are written by the agent: success criteria, risks, free-text next steps, and the "waiting on" list. The agent sets them with `homebase push --set <field>`, and the server stores them with a timestamp. With no session running, authored fields keep their last value and show their age. Derived fields keep updating.

The shell is a fixed renderer over that model. The profile chooses sections from a closed vocabulary of section types (table, list, counts, timeline, text) and configures each one, so a project with no PRs has no PR table. Adding a new section type is a skill release, not something evolution does by itself. The shell is republished only when the profile changes or when the snapshot is refreshed (see Freshness layers). Live data changes never need a republish.

### Freshness layers

1. **Snapshot.** The last model is embedded in the page. Viewers without `mcp` or `db` see it, labeled with its age. The skill republishes the snapshot whenever a session runs the refresh step and the model has changed. With no session the snapshot goes stale and says so. Goal 6 therefore means useful and honestly dated, not current.
2. **Connector poll.** The page calls the server's `get_project` tool through `watchTool` every 30 seconds. One call returns the whole model.
3. **Ping.** A session writes `pings/<slug>` in the artifact database. The page subscribes with `onSnapshot` and calls `get_project` with `cache: false` the moment the ping changes.

The server refreshes itself two ways. A GitHub webhook calls its ingest endpoint on every PR, review, check and comment event. When a read finds a source older than its TTL, the server refreshes that source before replying, so a missed webhook costs at most one TTL.

### Writers

- **GitHub:** webhook plus on-read refresh. No session needed.
- **Beads:** the hosted server cannot reach the Dolt database on the owner's Mac, so a local sync process pushes the changes. `bd` 1.3.1 has a durable, ordered events journal (`bd events`, enabled with `bd config set events-journal true`) that records every committed issue mutation, and `bd list --json` returns issue id, title, status, priority, owner, dependency counts and timestamps. `homebase beads-sync` runs as a launchd job. It reads journal events since its saved cursor, fetches the changed issues as JSON, and posts them to the ingest endpoint in batches. If the journal is off or the cursor is lost, it falls back to a full `bd list --json` snapshot. The journal's retention floor is 7 days, so a gap longer than that also triggers the full snapshot. When the Mac is asleep, beads facts keep their last value and show their age. Raw `bd sql` writes bypass the journal, so the periodic full snapshot (every 10 minutes) catches them.
- **Claude-mem:** the claude-mem worker on the owner's Mac serves a local HTTP API (checked on 2026-12-05: `localhost:37777`, with a project-scoped search that returns observations and session summaries). `homebase mem-sync` reads decisions and session summaries for the project's repos and posts them to the ingest endpoint, so the page can show a "decisions and discoveries" section. Memory is private by default. Only observation types on an allowlist in the profile (decisions and session summaries to start) are sent, each is truncated, and the owner approves the allowlist during `homebase init`. Like beads, it updates only while the Mac is awake. The skill also reads claude-mem directly when it builds or refreshes a page, to find prior decisions about the project.
- **Agents and sessions:** Claude Code already records what each session is doing, so no hook is needed to read it. Checked on 2026-12-05: `~/.claude/sessions/<pid>.json` holds one entry per running session with `status` (busy or idle), `name`, `cwd`, `kind`, `startedAt` and `statusUpdatedAt`. Each session's transcript (`~/.claude/projects/<project>/<sessionId>.jsonl`) records every tool call with a timestamp. Subagents get their own transcript and a `meta.json` under that session's `subagents/` folder. `homebase agents-sync` watches those files and posts changes to the ingest endpoint. The page shows a "right now" panel: each session for the project's repos, whether it is busy or idle, how long since its last activity, its last tool call and the file or command it touched, and its subagents with a running or finished state. Only metadata goes up by default (names, status, tool names, paths, timestamps). Assistant and user text stay local unless the owner turns on one-line activity summaries. Sessions are matched to a project by `cwd` against the repos in `.homebase.json`, including worktrees under `.worktrees/`. This also updates only while the Mac is awake.
- **Other local facts** (spec and plan status): the `homebase push` command, called from hooks or by the agent, posts to the server's ingest endpoint with a bearer token.
- **Ping:** only a live Claude session can write it, because `write_db` is an Artifact tool action. A shell hook cannot call it. Instead, a PostToolUse hook on `git push` and `gh pr merge` injects an instruction into the running agent ("write the ping for <slug>"), and the skill's refresh step does the same write. The agent finds the slug and artifact URL in a `.homebase.json` file at the repo root, which `homebase init` creates. With no session, the page is 30 seconds behind, and that is acceptable.

### Page behavior

- Each section shows its source age, computed in the browser from `asOf`.
- A server that has not answered for 3 polls turns the banner to "live data unavailable, showing the snapshot from 14:02 UTC" (the snapshot's own timestamp).
- A viewer who has not allowed the connector sees the snapshot and a one-line prompt to open the Permissions panel.
- Per-viewer state (what changed since you last looked) lives under `data/users/<id>` in the artifact database. The page diffs the model against the viewer's last-seen model.
- The page writes usage events (tab opened, section expanded) to a `usage` collection. These feed profile evolution.

### Profile and evolution

The profile is a small JSON file per project: sources, section list, success criteria, what counts as blocked, which signals matter. The skill builds it from a short interview plus whatever it finds in the repo. It lives in the server next to the model and is versioned.

Evolution runs on the skill's refresh step. The agent reads usage events and comments, and proposes profile edits (drop a section nobody opens, add a section for a new kind of work). The owner approves each proposal in one line. Nothing changes the profile unattended.

### Verification

Before every publish the skill runs agent-browser against the generated local file at 390 px and 1100 px, in light and dark. It fails the publish on horizontal overflow, console errors, or a missing section. Screenshots are saved with the render.

After publish the page writes a heartbeat to the artifact database (its capability results and the model version it rendered). The skill reads it with `read_db` and reports what it exercised and what it could not.

### Security

- The server's MCP endpoint is authenticated with a secret path segment in v1, so anyone holding the connector URL can read the model. That is acceptable while the model holds only status data. It moves to OAuth when a second viewer needs it.
- The GitHub token is fine-grained and read-only, stored as a Vercel environment variable.
- Everything from GitHub (titles, bodies, comments) is untrusted. The shell sets it with `textContent` only, and the server rejects a model larger than 256 KB.
- Ingest and read use different credentials. The page can read; only `homebase push` and the GitHub webhook can write.

## Gap map

The audit of `project-artifact` listed 25 gaps in five groups. How each is addressed:

| Gap | Addressed by |
|---|---|
| A1-A5 freshness: no trigger, baked data, hand-edited HTML, unused state block, publish needs a session | Server cache, model/shell split, three freshness layers, ping from hooks |
| B1-B5 stale tool usage: `favicon`, full `<html>` skeleton, WebFetch, theme handling, FILL comments | New shell written to the current Artifact contract; no template comments |
| C1-C5 gathering: prose steps, unread threads, GitHub-only, untrusted markup, one-machine config | Server adapters, thread counts and bodies in the model, `push` for local sources, `textContent` rendering, config stored server-side |
| D1-D5 customization: fixed tabs, no learning, no profile, no feedback route, human-only attention list | Profile, usage events, comments read on refresh, agent actions as first-class next steps |
| E1-E5 verification: no visual check, no skill tests, no per-viewer delta, no fallback for null viewers, no hub | agent-browser gate, `data/users` last-seen diff, snapshot fallback, a `list_projects` tool for a hub page |

Skill tests (E2) are handled in the plan, not here: the skill gets pressure scenarios under `superpowers:writing-skills`.

## Phases

1. Server, CLI, shell, GitHub source, beads sync, agents-and-sessions panel, ping, snapshot fallback, verification gate, skill v2. This replaces `project-artifact` for software projects.
2. Spec and plan sources, claude-mem sync, last-seen diff, hub page.
3. Usage events, profile proposals, comment handling.

Each phase ships as its own PR sequence under the `/self-review` and `/pr-loop` flow.

## Setup and first target

- `homebase init` deploys the server to Vercel, provisions Upstash Redis, sets the environment variables, and writes `.homebase.json`, using the `vercel` and `gh` CLIs already signed in on the owner's machine.
- `homebase connect <repo>` registers the GitHub webhook through `gh`, which needs repo admin. The owner has that on their own repos.
- Registering the custom connector in claude.ai and allowing it on the page are manual, one time per viewer. The runbook documents both, and the artifact declares the connector in its `mcp` capability.
- v1 targets repos under one owner (`joeblackwaslike`), so one fine-grained token covers them. Multiple owners need a GitHub App and are out of scope.
- Phase 1's first project is ai-review-bot. Its existing page is replaced in place at the same artifact URL. `project-artifact` is left installed until Home Base covers software projects, then dropped from the owner's setup.

## Decisions made by the author, for review

- The skill lives in agent-skills; the package lives in a separate repo (`home-base`) started from spinup-ts, because an npm package with a deploy target does not belong inside a plugin repo.
- Server auth is a secret path segment in v1. OAuth is deferred until a second viewer needs it.
- Data store is Upstash Redis, matching ai-review-bot.
- GitHub access is a fine-grained read-only token, not a GitHub App, until more than one owner exists.
- The 30-second poll floor is accepted. Faster updates come from the ping only.

## Open questions

- Claude-mem observations can contain code, paths and secrets pasted into a session. The allowlist and truncation limit what leaves the machine, but whether the worker's search API supports filtering by observation type is unverified and decides how the filter is built.

- What should evolve first? The owner has not said yet. The design assumes usage-driven section changes and defers the rest.
- Can a scheduled cloud agent write the artifact database? If it can, the ping no longer needs an open session. Untested.
- Does a second viewer's connector setup work as one step? Untested, needs a second account.
- Retention: how long the change log and usage events are kept.

## Throwaway spike assets

These were built to measure the facts above and should be removed after approval: the Vercel project `homebase-mcp-spike`, the `Home Base Spike` connector, and the artifacts "Sync Spike" and "Connector Spike".
