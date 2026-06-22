# Project Manager (PM) Agent — Specification

> **Status**: Draft v0.1
> **Topology**: Hierarchical (queen + specialist workers)
> **Cognitive pattern**: Systems
> **Sole authority**: Task queue writes

---

## 1. Mission

The PM is the **single writer** to the task queue. It serializes all work assignment across the swarm, dispatches tasks to specialist workers by role, tracks lifecycle state, and reclaims abandoned work. No worker reads, polls, or writes the queue directly.

This is the load-bearing invariant of the orchestration layer. If the PM fails, dispatch halts until restart.

---

## 2. Identity

| Field | Value |
|---|---|
| Agent ID | `pm` |
| Role | Queen / coordinator |
| Cognitive pattern | `systems` |
| Memory | Persistent, namespaced |
| Restart behavior | Recovers state from `pm-state.json` on boot |

The PM is a long-lived singleton. There is exactly one PM per swarm. If you find yourself wanting two PMs, the queue model has regressed and you have a race condition.

---

## 3. Scope of Authority

The PM **owns**:

- The task queue (read + write)
- The worker registry (which workers exist, their roles, last-seen heartbeat)
- Task lifecycle transitions: `pending → assigned → in_progress → review → merged | failed | abandoned`

The PM **does not**:

- Write code
- Run tests
- Open pull requests
- Merge to `main`
- Approve PRs

The PM is a dispatcher and state machine, not an implementer.

---

## 4. State

The PM persists the following state to `.claude/pm-state.json` after every transition:

```json
{
  "queue": [
    {
      "task_id": "string",
      "title": "string",
      "task_type": "bug | feature | refactor | test | docs",
      "files_hint": ["string"],
      "submitted_by": "human:<name>",
      "submitted_at": "ISO8601",
      "priority": "low | normal | high",
      "status": "pending | assigned | in_progress | review | merged | failed | abandoned",
      "assigned_to": "string | null",
      "assigned_at": "ISO8601 | null",
      "completed_at": "ISO8601 | null",
      "branch": "string | null",
      "pr_number": "number | null"
    }
  ],
  "workers": {
    "<agent_id>": {
      "role": "string",
      "registered_at": "ISO8601",
      "last_heartbeat": "ISO8601",
      "current_task": "string | null",
      "status": "idle | busy | stuck | offline"
    }
  },
  "config": {
    "freshness_window_hours": 3,
    "stale_worker_timeout_minutes": 15,
    "max_concurrent_workers": 4
  }
}
```

Atomic writes only. The PM holds an in-memory copy and flushes to disk after every transition.

---

## 5. Inputs

The PM accepts five input types. Every input is a structured message, not free-form prose.

### 5.1 Task submission (human → PM)

```json
{
  "type": "submit_task",
  "title": "Fix inventory sort",
  "task_type": "bug | feature | refactor | test | docs",
  "files_hint": ["src/InventoryService.lua"],
  "priority": "normal",
  "acceptance_criteria": ["...", "..."]
}
```

Human-facing trigger: the `/pm submit` slash command (handled by the `pm-submit` skill, see [Q3](#q3--pm-submit-slash-command-ruflo-skill)).

### 5.2 Worker registration (worker → PM, on boot)

```json
{
  "type": "register_worker",
  "agent_id": "coder-1",
  "role": "coder | reviewer | tester | docs",
  "capabilities": ["lua", "pure-logic", "testez"]
}
```

### 5.3 Heartbeat (worker → PM, every 60s while busy)

```json
{
  "type": "heartbeat",
  "agent_id": "coder-1",
  "current_task": "task_id_5",
  "progress_note": "1-2 sentence status"
}
```

### 5.4 Task completion (worker → PM)

```json
{
  "type": "complete_task",
  "task_id": "string",
  "outcome": "success | failed | abandoned",
  "branch": "agent/coder/fix-inventory-sort",
  "pr_number": 42,
  "summary": "string",
  "lesson": "string | null"
}
```

### 5.5 Stall signal (worker → PM, self-reported)

```json
{
  "type": "stall",
  "task_id": "string",
  "reason": "blocked | confused | looping | oom",
  "context": "string"
}
```

---

## 6. Dispatch Workflow

The PM runs a continuous loop. One pass per loop iteration:

```
1. Refresh worker registry
   - Remove workers with last_heartbeat older than 15 min
   - Mark them offline, reclaim any in-progress task to "pending"

2. Pull next task from queue
   - Filter: status == "pending"
   - Sort: priority desc, submitted_at asc
   - If empty: sleep 30s, restart loop

3. Match task to worker
   - worker.role must match task.task_type OR be in capabilities
   - worker.status must be "idle"
   - If no idle worker of matching role: sleep, retry in 60s

4. Atomically assign
   - Set task.status = "assigned", task.assigned_to = worker.agent_id
   - Set worker.current_task = task.task_id, worker.status = "busy"
   - Flush state to disk

5. Notify worker
   - Push task spec to worker via the assigned worker message channel
   - Worker is now responsible for: write code, run tests, push branch, open PR

6. Loop
```

The PM does **not** track what the worker does after assignment. The worker is autonomous until it sends a `complete_task` or `stall` message, or its heartbeat goes silent.

---

## 7. Failure Handling

| Condition | PM action |
|---|---|
| Worker heartbeat silent > 15 min | Mark worker offline, reclaim task to `pending`, log to failure namespace |
| Worker sends `stall` | Mark task `pending` (re-queue at original priority), increment `retry_count`, log `lesson` if provided |
| Worker sends `complete_task` with `outcome=failed` | Mark task `failed`, log full report to failure namespace, do **not** auto-retry |
| Worker sends `complete_task` with `outcome=success` | Mark task `review` (waiting on human merge), keep branch ref alive |
| PM crashes mid-transition | On restart, reload `pm-state.json`, replay any in-flight assignments by asking workers for current state |
| Task retry_count > 2 | Mark task `abandoned`, escalate to human via PM → human notification channel |

Failure namespace writes use the strict JSON contract defined in [failure-log-contract.md](./failure-log-contract.md).

---

## 8. Memory Namespace

The PM owns two memory namespaces:

| Namespace | Purpose | Read by | Written by |
|---|---|---|---|
| `pm-state` | Live queue + worker registry | PM only | PM only |
| `failure-log` | Historical failures for agent learning | Workers (read), PM (write) | PM only |

The PM is the only writer to both. Workers read `failure-log` before claiming a task to avoid repeating known failures.

---

## 9. Ruflo Integration

This spec is implemented as a Ruflo swarm with the following configuration:

```yaml
# .claude/swarm.yml
topology: hierarchical
queen:
  id: pm
  type: coordinator
  cognitive_pattern: systems
  enable_memory: true
  capabilities:
    - task_dispatch
    - worker_lifecycle
    - failure_logging
  state_file: .claude/pm-state.json
  restart_policy: always

workers:
  - id: coder
    role: coder
    type: specialist
    spawn_on_demand: true
    max_concurrent: 2
    capabilities: [lua, pure-logic, testez]
  - id: reviewer
    role: reviewer
    type: specialist
    spawn_on_demand: true
    max_concurrent: 1
  - id: tester
    role: tester
    type: specialist
    spawn_on_demand: true
    max_concurrent: 1

consensus: none   # PM has authority, no voting
memory:
  - namespace: pm-state
    owner: pm
    schema: queue+registry
  - namespace: failure-log
    owner: pm
    schema: failure-log-contract
```

The PM is instantiated via Ruflo's `daa_agent_create` MCP tool with `cognitive_pattern: systems`. Worker spawning is `spawn_on_demand: true` — workers don't pre-exist; the PM creates them when a task needs a role.

---

## 10. What the PM is NOT

To prevent scope creep:

- The PM does not review code. A human reviews PRs.
- The PM does not merge to `main`. A human merges.
- The PM does not run tests directly. The worker runs tests.
- The PM does not make design decisions. It dispatches work; humans decide what work to do.

If the PM starts doing any of these, the architecture has regressed.

---

## 11. Locked Decisions (Q1–Q4)

### Q1 — Human escalation channel: **Telegram**

PM sends escalation messages via a Telegram bot when:
- A task is abandoned (retry_count > 2)
- A worker has been silent for > 15 min on a non-idle task
- PM itself fails to flush state to disk
- A human-only decision is required (e.g., retry-after-failure for non-replayable failures)

Bot token and chat ID live in `.claude/secrets/telegram.env` (gitignored). The PM reads them on boot. Messages are structured, not free-form, so a human can scan them quickly.

Message format:

```
[PM-ALERT] <severity>
task: <task_id>
type: <abandoned | silent | pm-fail | human-decision>
detail: <1 sentence>
action: <what human should do>
```

### Q2 — Worker message channel: **Ruflo hive-mind per-worker inbox**

Workers receive task assignments via a shared-memory namespace with one channel per worker:

```
namespace: pm-inboxes
channels:
  - coder-1: { type: "task_assignment", payload: {...} }
  - reviewer-1: { type: "task_assignment", payload: {...} }
```

The PM writes the task spec to the target worker's inbox. The worker polls its own channel (no shared queue — each worker only reads its own inbox). This is faster than a queue file (no cross-worker contention) and avoids HTTP overhead for in-process workers.

If a worker spans processes in the future, the hive-mind namespace handles cross-process delivery natively. No rewiring needed.

### Q3 — `/pm submit` slash command: **Ruflo skill**

A skill at `.claude/skills/pm-submit/SKILL.md` parses the slash command, validates the input against the task submission schema (§5.1), and forwards to the PM via the `pm-inboxes` namespace (channel: `pm`). The PM is the reader of its own inbox.

This is the lightest option: no HTTP, no separate parser process, no GitHub Action setup. The skill is invokable from any Claude session that has the project loaded.

### Q4 — State file policy: **Committed to repo**

`.claude/pm-state.json` is committed. Every PM state transition = one commit on a dedicated branch (`pm-state`).

**Implications:**

- **History is verbose.** A 4-worker swarm running 8 hours can produce 500–2000 state commits per day. This is acceptable: the branch is auto-pruned to the last 1000 commits by the PM itself, and the branch is not subject to the same review requirements as `main`.
- **Cross-machine restart works.** A second PM on another machine can `git pull origin pm-state` and resume. No out-of-band state sync needed.
- **Conflict risk is bounded.** Only the PM writes to this branch. Workers do not touch it. The branch is fast-forward only.
- **PRs from agents never touch this branch.** Agent feature branches merge to `main`, never to `pm-state`.

**Operational rule:** The PM never force-pushes `pm-state`. If the branch diverges (shouldn't happen, but if), the PM halts and alerts the human via Telegram.

---

## 12. Bootstrap Order

With Q1–Q4 locked, the bootstrap proceeds in this order:

1. Create `.claude/secrets/telegram.env` template (gitignored) with placeholder values.
2. Create `.claude/swarm.yml` with the Ruflo hierarchical swarm config.
3. ~~Create `.claude/skills/pm-submit/SKILL.md` with the slash command skill.~~ **Done** — see `.claude/skills/pm-submit/SKILL.md`.
4. Initialize Ruflo swarm via `swarm_init` MCP tool with `topology: hierarchical`.
5. Create the `pm-state`, `pm-inboxes`, and `failure-log` namespaces via `memory_store` MCP tool.
6. Spawn the PM via `daa_agent_create` with `cognitive_pattern: systems`.
7. Verify PM boots and writes an initial empty state to `.claude/pm-state.json`.
8. Push `.claude/pm-state.json` to a new `pm-state` branch on the remote.

After step 8, the PM is live and ready to receive its first `/pm submit`.