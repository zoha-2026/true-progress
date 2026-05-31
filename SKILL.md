---
name: true-progress
description: "Report real, Telegram-visible progress for long or multi-step tasks without exposing tool chatter."
---

# True Progress

Use when a user task may take >30 seconds, has multiple phases, runs scripts/tests, waits on Claude/ACP/subagents/background work, restarts services, or when the user asks about progress discipline.

Goal: visible progress with evidence, not vibes.

## Contract

- Start visibly: scope, first phase, and safety boundary.
- For long local work, create or update a small `STATUS.md`/run register before or during the first phase.
- Progress messages must be based on observable state: file counts, output paths, mtimes, process/subagent state, logs, test counts, or named blockers.
- Use one of the visible bridge prefixes when the update must reach Telegram mid-turn:
  - `真实进度：...`
  - `阶段进度：...`
  - `进度更新：...`
  - `我开始...`
- Do not send raw tool names, commands, stdout tails, or internal event labels as progress.
- Do not invent percentages. If no new evidence exists, say exactly what is known and what is still waiting.
- Keep keepalive separate: `仍在处理中…` is liveness only; it is not progress.
- End with result + evidence; Telegram direct chats still need the separate final `任务结束` handled by the normal completion contract/keepalive.

## Workflow

1. Define phases in your own head or `update_plan`; tell the user the immediate boundary.
2. Make the task observable:
   - local scripts: `STATUS.md`, logs, output dir, row/file counts, checkpoints;
   - background processes: process id + watched output/log path;
   - Claude/subagents: child session key/task name and what answer is expected;
   - external/API work: batch counts, retry/backoff status, last successful item.
3. Before a long wait, record what you will check next.
4. At each milestone or ~30–60 seconds:
   - inspect observable state first;
   - send a concise visible update with stage, evidence, and next step.
5. On stalls/blockers:
   - state the blocker and last evidence;
   - say whether you are retrying, narrowing scope, or asking the user.
6. Before finalizing, verify outputs/tests and update the run register if one exists.

## Message shapes

See `references/message-shapes.md` for copyable patterns.
