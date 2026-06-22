# Failure Log — JSON Contract

> **Owner**: PM (sole writer)
> **Readers**: Workers (read before claiming tasks), humans (audit)
> **Strict**: yes — write-hook rejects malformed entries

This contract defines the schema for every entry in the `failure-log` memory namespace. The PM is the only thing that writes. The write-hook validates the schema before the entry lands. Garbage in shared memory is the failure mode this contract prevents.

---

## Schema

```json
{
  "task_id": "string (required)",
  "agent_id": "string (required)",
  "agent_role": "string (required)",
  "timestamp": "ISO8601 (required)",
  "outcome": "success | failed | abandoned (required)",
  "failure_type": "lint | test | merge_conflict | timeout | runtime | unknown (required when outcome=failed, else null)",
  "files_touched": ["string (paths)"],
  "branch": "string (required when branch was created)",
  "pr_number": "number | null",
  "summary": "string (required, 1-2 sentences)",
  "lesson": "string (required when outcome=failed)"
}
```

---

## Field Rules

| Field | Required when | Validation |
|---|---|---|
| `task_id` | always | non-empty string, must match an entry in PM queue |
| `agent_id` | always | non-empty string, must match a registered worker |
| `agent_role` | always | one of `coder`, `reviewer`, `tester`, `docs` |
| `timestamp` | always | ISO 8601 with timezone |
| `outcome` | always | enum: `success`, `failed`, `abandoned` |
| `failure_type` | outcome == `failed` | enum above; reject `null` if outcome is `failed` |
| `files_touched` | always | array, may be empty |
| `branch` | branch was created | non-empty string, must start with `agent/` |
| `pr_number` | outcome == `success` and PR opened | integer >= 1 |
| `summary` | always | 1-500 chars, no leading/trailing whitespace |
| `lesson` | outcome == `failed` | 1-300 chars |

---

## Reject Conditions

The write-hook rejects (does not write) when:

- Any required field is missing
- `outcome=failed` but `lesson` is empty or missing
- `outcome=failed` but `failure_type` is `null` or `unknown`
- `summary` is empty or exceeds 500 chars
- `branch` is set but does not start with `agent/`
- `timestamp` is not parseable ISO 8601
- `task_id` does not match any entry in the PM queue

The PM logs the rejection event separately (does not retry, does not amend).

---

## Read Pattern (workers)

Before claiming a task, workers query the failure-log namespace:

```
search: files_touched ∩ current task's files_hint, ordered by timestamp desc, limit 10
```

If any recent entry has `failure_type` matching the worker's current task type, the worker should read the `lesson` field before proceeding. Workers do not block on failure-log reads — they proceed, but with awareness.

---

## Why Strict

The failure log is read by **future agents** that have no other context. A loose entry ("something broke with inventory") is worthless. A strict entry with `lesson: "InventoryService.lua has a circular require cycle — flatten dependency graph before editing"` is actionable.

Strict reject is cheaper than garbage accumulation. One bad entry doesn't kill the system. A thousand bad entries do.

---

## Example Entries

### Lint failure (rejected by pre-commit)

```json
{
  "task_id": "task-0042",
  "agent_id": "coder-1",
  "agent_role": "coder",
  "timestamp": "2026-06-22T14:32:11Z",
  "outcome": "failed",
  "failure_type": "lint",
  "files_touched": ["src/InventoryService.lua"],
  "branch": null,
  "pr_number": null,
  "summary": "Selene blocked commit: src/InventoryService.lua references Instance.new() in /src/pure/InventoryService.lua.",
  "lesson": "Inventory service must remain instance-agnostic. Move any Instance touch into /src/studio-only/ wrapper."
}
```

### Successful task

```json
{
  "task_id": "task-0041",
  "agent_id": "coder-1",
  "agent_role": "coder",
  "timestamp": "2026-06-22T13:18:02Z",
  "outcome": "success",
  "failure_type": null,
  "files_touched": ["src/Matchmaking.lua", "src/Matchmaking.spec.lua"],
  "branch": "agent/coder/matchmaking-cooldown",
  "pr_number": 87,
  "summary": "Added cooldown logic to matchmaking module. Pure Lua, 12 TestEZ specs passing.",
  "lesson": null
}
```

### Abandoned after retry exhaustion

```json
{
  "task_id": "task-0039",
  "agent_id": "coder-2",
  "agent_role": "coder",
  "timestamp": "2026-06-22T11:45:00Z",
  "outcome": "abandoned",
  "failure_type": "merge_conflict",
  "files_touched": ["src/InventoryService.lua", "src/PlayerData.lua"],
  "branch": "agent/coder/inventory-stacking",
  "pr_number": null,
  "summary": "Rebase failed twice due to PlayerData.lua rewrite. PM escalated to human.",
  "lesson": "PlayerData is the most-edited file in the project — coordinate before opening an inventory branch that touches it."
}
```