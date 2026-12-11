# Safeguards

Three independent layers keep agent-driven production safe: **human approval gates**, **deterministic verification** and **generation-credit controls**.

## 1. Human approval gates ✅

Only the owner approves:

| Gate | Examples |
|---|---|
| Concept | Topic, direction, emotional destination |
| Script | Final narration text |
| Visual style | Character design, palette, canonical references |
| Animatic | Timing and structure before full production |
| Final cut | The finished episode |
| Publishing | Release and its public metadata |

Agents may recommend, but they record recommendations separately from owner decisions. Technical success is never reported as creative success.

## 2. Deterministic verification ✅

Every gate is a script with a reproducible exit code:

| Check | When | What it enforces |
|---|---|---|
| **Pacing** | Before rendering | Shot lengths, roles and intensity, and spacing of key events. It also guards against "slower is automatically better". |
| **Readability** | Before and after rendering | Every on-screen text stays fully visible long enough to read at 150, 160 and 180 wpm |
| **Text exposure** | After rendering | Measures how long each text is actually fully visible by counting text pixels in a separate matte render, frame by frame |
| **Contrast** | After rendering | The measured contrast must be at least 4.5:1. 📋 This is currently checked by a person; automatic enforcement is planned. |
| **Consistency** | Before production | Storyboard, inventory and timing agree (0 errors required) |
| **Renderer tests** | On change | Unit tests and acceptance checks on fixtures |

Failures are fixed **by adding time or cutting content, never by shortening reading time**. Each failure gets at most three fix attempts. After that, the agent stops, records the blocker and escalates.

Every completed task records the command, its output and the file path in a verification log.

## 3. Generation-credit safeguards ✅

| Control | How it works |
|---|---|
| **Owner approval in chat** | No subscription, purchase, generation credit or paid API call happens without explicit approval |
| **Spend guard (code)** | A pre-tool-use hook classifies every generation tool call an agent makes. Known-free tools pass. Paid, upload, sharing, destructive and unknown tools require confirmation. Billing administration and direct-API bypass routes are denied. Any internal error denies the call. |
| **Guard self-test** | 73 of 73 cases pass. A sentinel input proves the hook is live without spending anything. |
| **Tamper protection** | Edits to the guard, the settings or the budget require owner confirmation. The production agent can't raise its own limits. |
| **One budget, one ledger** | All agents and platforms share a single budget file and an append-only ledger of actual costs |
| **One paid-job lock** | Only one paid generation job runs at a time, so jobs are never duplicated and costs stay attributable |
| **Pre-call estimation** 🧪 | The API client estimates cost before sending and refuses calls over budget. Identical requests are served from cache. |
| **No unattended runs** | Platforms without a native credit cap are never run unattended |

**Scope:** the guard covers the supported agent-mediated generation routes, that is, generation tool calls made by agents, plus known bypass routes from agent shells. It does not control manual actions the director takes in web apps, or work done on external platforms and by external agents (for example narration generation or Instinct's production work). Those stay under the human approval rule, not under code enforcement.
