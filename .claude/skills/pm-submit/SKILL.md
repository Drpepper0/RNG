---
name: "PM Submit"
description: "Submit a task to the Project Manager for assignment to a worker agent. Use when the user says '/pm submit', 'submit a task to the PM', 'queue this for an agent', or wants a human to file a task that will be picked up by the worker swarm."
---

# PM Submit

## What This Skill Does
Parses a `/pm submit` slash command from the user, validates the input against the PM task-submission schema, and forwards the structured task to the PM via the `pm-inboxes` namespace (channel: `pm`).

The PM reads its own inbox, dispatches to an appropriate worker, and updates the queue. This skill does **not** assign the task — only the PM does that.

---

## Usage

User invokes: `/pm submit <free-form description>`

Example:
```
/pm submit Fix the inventory sort — items are sorted by ID but should be sorted by rarity tier, then by ID within tier. Touches src/InventoryService.lua and src/InventoryService.spec.lua.
```

The skill extracts structured fields from the free-form description, asks the user to confirm missing required fields, then forwards.

---

## Required Fields (from PM spec §5.1)

| Field | Source | Required |
|---|---|---|
| `title` | First sentence of description, or explicit `title: ...` | yes |
| `task_type` | One of: `bug`, `feature`, `refactor`, `test`, `docs` | yes — ask if missing |
| `files_hint` | Extracted from `touches <path>` or `in <path>` patterns | no |
| `priority` | `low`, `normal`, `high` — defaults to `normal` | no |
| `acceptance_criteria` | Numbered list or `criteria: ...` lines | yes — ask if missing |

If `task_type` or `acceptance_criteria` cannot be inferred, ask the user one question at a time before forwarding.

---

## Workflow

1. **Parse** the user's free-form description.
2. **Extract** structured fields. List any that are missing.
3. **Ask** the user for each missing required field, one at a time. Do not dump a form.
4. **Construct** the structured message (see schema below).
5. **Validate** the message locally against the schema. If invalid, refuse to send and tell the user why.
6. **Forward** to the PM by writing to the `pm-inboxes` namespace, channel `pm`.
7. **Confirm** to the user: "Submitted. PM will dispatch when a worker is available. You'll get a Telegram alert if it stalls or fails."

---

## Schema (forwarded message)

```json
{
  "type": "submit_task",
  "title": "string",
  "task_type": "bug | feature | refactor | test | docs",
  "files_hint": ["string"],
  "priority": "low | normal | high",
  "acceptance_criteria": ["string"]
}
```

Matches `pm-spec.md` §5.1 exactly. Do not add fields. Do not omit required ones.

---

## Anti-Patterns

- ❌ Forwarding without confirming missing required fields.
- ❌ Inferring `task_type` based on vibes (e.g., "refactor" for any code change). If unsure, ask.
- ❌ Adding free-form prose to the message body. The PM is structured-only.
- ❌ Forwarding directly to a worker. Workers only read their own inbox — they don't receive from skills.
- ❌ Telling the user "submitted!" before the PM write confirms. Wait for the write to land.

---

## What This Skill Does NOT Do

- Does not assign the task to a specific worker (PM does).
- Does not create a branch (worker does after assignment).
- Does not open a PR (worker does).
- Does not validate against the failure-log namespace (worker does that on claim).

This skill is a thin wrapper: parse → validate → forward. If you find yourself wanting to add logic here, that logic probably belongs in the PM instead.

---

## Failure Behavior

If the PM inbox write fails:

- Tell the user: "Could not reach the PM. The swarm may be down. Try `/pm status` or check `pm-state` branch on the remote."
- Do **not** retry silently. The user should know the message didn't land.

If the local validation fails:

- Tell the user which field is missing or invalid.
- Do not modify the user's description to make it pass — make them confirm the corrected version.