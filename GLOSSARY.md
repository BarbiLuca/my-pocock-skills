# Matt Pocock Skills

A collection of agent skills (slash commands and behaviors) loaded by Claude Code. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup-matt-pocock-skills`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues: GitHub Issues, Linear, a local `.scratch/` markdown convention, or similar. Skills like `to-tickets`, `to-spec`, and `triage` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker**: a bug, task, spec, or slice produced by `to-tickets`.
_Avoid_: ticket (use only when quoting external systems that call them tickets, or for a **Decision ticket** or **Smoke ticket**, see below)

**Decision ticket**:
A `wayfinder` unit: a child **Issue** of a `wayfinder:map` holding a *question* whose resolution is a decision, not a slice of a build to execute. The **decision** qualifier is what keeps it distinct from an implementation ticket; `wayfinder` introduces the term, then uses "ticket".

**Smoke ticket**:
An **Issue** that `to-tickets` adds to a breakdown so a person verifies, on the running app, the slices that block it. It holds a list of **Smoke checks**, carries the `ready-for-human` **Triage role**, and is blocked by every slice it verifies. The **smoke** qualifier is what keeps it distinct from an implementation ticket.
_Avoid_: verification issue, QA ticket, test ticket

**Smoke check**:
A single step inside a **Smoke ticket**: an action on the running app plus the outcome expected from it, describing behaviour rather than files or commands.
_Avoid_: smoke test (ambiguous between one check and the whole **Smoke ticket**)

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `docs/agents/triage-labels.md`.

**Parent issue**:
An **Issue** that owns **Sub-issues** through the **Issue tracker**'s native parent relation.
_Avoid_: epic, umbrella issue, tracking issue

**Sub-issue**:
An **Issue** attached to exactly one **Parent issue** through the tracker's native parent relation; the slices `to-tickets` publishes are Sub-issues of the issue they came from.
_Avoid_: child issue, subtask, ticket

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- A **Smoke ticket** is an **Issue**; it holds one or more **Smoke checks** and is blocked by the slices it verifies
- A **Parent issue** owns many **Sub-issues**; a **Sub-issue** has exactly one **Parent issue** and never owns Sub-issues of its own

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
