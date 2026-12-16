---
name: bob-shell-delegate
description: >-
  Use this skill when the user asks you to delegate a coding task to IBM Bob
  Shell, or to plan a task, let Bob Shell implement it, and then review the
  result. The skill documents Bob Shell command-line usage and gives a
  plan-delegate-review workflow. Triggers include "use Bob Shell", "bob run",
  "let Bob do it", and "delegate this to Bob".
---

# Delegate a task to Bob Shell

## 1. Purpose

This skill helps you drive IBM Bob Shell from the command line.
Bob Shell is an IBM AI coding agent for the terminal.
You write a plan. Bob Shell implements the plan. You check the result.

All natural-language text in this skill follows ASD-STE100 Simplified
Technical English.

## 2. When to use this skill

Use this skill when one of these is true:

- The user asks you to give a task to Bob Shell.
- The user asks you to plan work and let Bob Shell do the work.
- The user asks you to review work that Bob Shell made.

Do not use this skill for normal work that you can do yourself.
Use it only when the user wants Bob Shell to do the implementation.

## 3. Prerequisites

Check these items before you start Bob Shell:

1. Bob Shell is installed. Run `bob --version` to confirm.
   Use version 2.0.9 or later.
2. The API key is set. Bob Shell reads the key from the `BOB_API_KEY`
   environment variable. Without the key, `bob run` stops with an
   authentication error.
3. The license is accepted. For automation, add the `--accept-license` flag,
   or Bob Shell waits for input and the session hangs.
4. The folder is trusted. Add the `--trust` flag the first time, or mark the
   folder as trusted before you run the task.

Note: do not print the API key. Do not send the key to any external service.

## 4. Bob Shell command reference

### 4.1 Two run modes

- Interactive mode: `bob chat`. Use this mode for a conversation.
- Non-interactive mode: `bob run`. Use this mode for automation.

For this workflow, always use `bob run`. It does not wait for input.
With `bob run`, Bob Shell pre-approves all tools and does not ask you to
approve each tool call.

### 4.2 The `bob run` command

Syntax:

```
bob run [options] [prompt...]
```

Ways to pass the prompt:

```
bob run "Explain this project"
echo "Explain this project" | bob run
cat prompt.txt | bob run
cat buildError.txt | bob run "Explain this build error"
bob run "Summarize the functionality in @src/main.js"
bob run "Review @bigFile.java" > review.md
npm run start 2>&1 | bob run "Help me understand and fix this error"
```

Use the `@` prefix to point Bob Shell at a file, for example `@src/main.js`.

### 4.3 Important options for `bob run`

| Flag | Function |
|------|----------|
| `--mode <mode>` | Set the start mode: `agent`, `plan`, or `ask`. |
| `--format <format>` | Set the output format: `pretty`, `json`, or `stream-json`. |
| `--max-cost <bobcoins>` | Stop the session after this spend. |
| `--max-turns <n>` | Stop the session after this number of turns. |
| `--command-security` | Check each shell command and block harmful commands. |
| `--disable-mcp` | Turn off all MCP servers for the session. |
| `--disable-subagents` | Turn off subagent spawning for the session. |
| `--disable-tool-groups <groups>` | Turn off tool groups, for example `execute,mcp`. |
| `--workspace <path>` | Set the workspace directory. |
| `--config-dir <path>` | Set the directory for skills, modes, and extensions. |
| `--log-level <level>` | Set the log level: `error`, `warn`, `info`, `debug`, or `trace`. |
| `--resume <task-id>` | Continue a previous task by its task ID. |
| `--resume latest` | Continue the most recent task. |
| `--team-id <id>` | Run under a team context. |
| `--trust` | Mark the current folder as trusted. |
| `--accept-license` | Accept the IBM license and continue without a prompt. |

### 4.4 Modes

- `agent`: Bob Shell reads, writes, and runs commands to finish the task.
- `plan`: Bob Shell designs the work and does not change files.
- `ask`: Bob Shell answers questions and does not change files.

For the implementation step, use `--mode agent`.

### 4.5 Output formats

- `pretty`: human-readable text. This is the default.
- `json`: one JSON object after the session ends. Use it for a final summary.
- `stream-json`: one JSON event per line (NDJSON). Use it to follow progress.

JSON example:

```
bob run --format json "What is the entry point?" > result.json
```

Stream example:

```
bob run --format stream-json "Audit @src/" | grep '"type":"result"' | jq '.last_message'
```

The JSON object holds `type`, `timestamp`, `status`, `stats`, and
`last_message`. The `stats` field holds the task ID, token counts, the
duration, the session cost, and the tool calls.

### 4.6 Task list and resume

```
bob --list-tasks
bob --list-tasks all | jq '.id'
bob run --resume <task-id> "Continue from where we left off"
bob run --resume latest "Keep going"
```

Use `--resume` to send refinements to the same task. The task keeps its
context.

### 4.7 Configuration files

- User settings: `~/.bob/settings/settings.json`
- Project settings: `<workspace>/.bob/`
- Auth tokens: `~/.bob/settings/auth-secrets.json`

Command-line flags override file values for the current session.

For automation, set these values in `settings.json`:

```
{
  "session": {
    "maxTurns": 100,
    "defaultMode": "agent"
  },
  "telemetry": {
    "enabled": false
  }
}
```

### 4.8 Slash commands

Slash commands work in interactive mode. Type `/` to open the menu.
Built-in commands include `/mode` and `/compact`.
Write custom commands as markdown files in `.bob/commands/` or
`~/.bob/commands/`. The file name sets the command name, for example
`review.md` becomes `/review`.

## 5. The plan-delegate-review workflow

Follow these six steps in order.

### Step 1: Receive and understand the task

1. Read the user task.
2. Read the target repository guidance, for example `AGENTS.md` and `README`.
3. Check the repository state with `git status --short` and `git remote -v`.
4. Ask the user for missing details if the task is not clear.

### Step 2: Write the plan with two sections

Write one plan file. Save the file in the `ai-plans/` directory.
Use a descriptive name, for example `ai-plans/<task-name>-plan.md`.

The plan has two sections.

Section A — Human brief:

- Write a short summary for the user.
- State the goal in one or two sentences.
- List the main changes as short bullet points.
- State the risks and the test method.
- Keep this section short.

Section B — Bob instructions:

- Write very detailed, step-by-step instructions for Bob Shell.
- Name every file to change with its full path.
- Describe each change in exact terms.
- State the commands to build and to test.
- State the acceptance criteria.
- State the constraints, for example "do not change public APIs".
- Add the formatting rules: no trailing whitespace, no whitespace-only lines.

Show Section A to the user. Ask the user to approve the plan before you
continue. Use the plan template in section 6.

### Step 3: Trigger Bob Shell

1. Set the working directory to the target repository.
2. Confirm that `BOB_API_KEY` is set.
3. Pass Section B as the prompt. Pipe the file content to `bob run`.
4. Use agent mode, the command-security flag, and cost and turn limits.

Recommended command:

```
cat ai-plans/<task-name>-plan.md | bob run \
  --mode agent \
  --accept-license \
  --trust \
  --command-security \
  --max-turns 40 \
  --format stream-json | tee ai-plans/<task-name>-bob-run.ndjson
```

Note: the pipe sends the full plan file. If you want to send only Section B,
first write Section B to its own file, for example
`ai-plans/<task-name>-bob.md`, and pipe that file.

Watch the stream output. Wait for the `result` event. Record the task ID
from the output.

### Step 4: Review the work

1. Read the files that Bob Shell changed. Use `git diff`.
2. Check the change against the acceptance criteria in Section B.
3. Run the build and the tests for the target repository only.
4. Check the formatting rules: no trailing whitespace, no whitespace-only lines.
5. Make a short list of problems and gaps.

### Step 5: Ask for refinements if necessary

If the review finds problems, send a refinement prompt to the same task.
Use `--resume` to keep the context.

```
bob run --resume <task-id> --mode agent --accept-license \
  "Fix these problems: <list the problems here>"
```

Repeat Step 4 and Step 5 until the work meets the acceptance criteria, or
until the user tells you to stop.

### Step 6: Write the human report

Write a short report for the user. Follow ASD-STE100. Include:

- What Bob Shell changed.
- What you verified, for example the build and the test results.
- Any remaining gaps or risks.
- The next step, if there is one.

Keep the report short. Do not include the full plan.

## 6. Plan template

Copy this template into `ai-plans/<task-name>-plan.md`.

```
# Plan: <task name>

## Section A — Human brief

- Goal: <one or two sentences>
- Changes:
  - <change 1>
  - <change 2>
- Risks: <short list>
- Test method: <how to verify>

## Section B — Bob instructions

### Context
- Repository: <path>
- Branch: <branch>
- Related files: <paths>

### Steps
1. <exact step with full file path>
2. <exact step with full file path>

### Build and test
- Build: <command>
- Test: <command>

### Acceptance criteria
- <criterion 1>
- <criterion 2>

### Constraints
- Do not change public APIs unless the task asks for it.
- No trailing whitespace. No whitespace-only lines.
- Follow the repository code style.
```

## 7. Safety notes

- Always use `--command-security` for automated runs.
- Always set `--max-turns` and, when possible, `--max-cost`.
- Never print the API key. Never send private data to an external service.
- Keep all changes inside the target repository.
- Respect dirty worktrees. Do not discard unrelated changes.
- Confirm outward-facing or hard-to-reverse actions with the user first.

## 8. Quick reference

| Action | Command |
|--------|---------|
| Check version | `bob --version` |
| Run a task | `bob run --mode agent "<prompt>"` |
| Run a plan file | `cat plan.md \| bob run --mode agent --accept-license` |
| Follow progress | `bob run --format stream-json "<prompt>"` |
| Get final JSON | `bob run --format json "<prompt>" > result.json` |
| Resume a task | `bob run --resume <task-id> "<prompt>"` |
| List tasks | `bob --list-tasks` |
