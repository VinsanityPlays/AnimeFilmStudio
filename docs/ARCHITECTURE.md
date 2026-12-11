# Architecture

AnimeFilmStudio is organised as **one repository, several agents and one human authority**. The repository is the single source of truth. Agents don't share memory or chat history: they share files, locks and evidence.

![Architecture](../assets/architecture.svg)

## Layers

| Layer | Components | Status |
|---|---|---|
| **Authority** | The owner, who acts as creative director: approves creative gates, character design, budgets and changes of direction | ✅ |
| **Agents** | Inside the repository: Claude Code, OpenAI Codex, research subagents. Outside it: ChatGPT (with the director) and Instinct, an external production agent that receives self-contained handover packages. | ✅ |
| **Coordination** | A shared operating manual, a live handover file with edit and paid-job locks, a Git worktree per parallel agent, and a project index | ✅ |
| **State and evidence** | The project state log, the decision register (proposals kept separate from owner decisions), the verification log and the spend ledger | ✅ |
| **Production pipeline** | Research → script → narration timing → storyboard → assets → composition → gates → review | ✅ |
| **Provider boundary** | A spend guard and a budget-capped client sit between agents and the paid generation routes they use | ✅ guard / 🧪 client |

## Multi-agent model

Agent roles are assigned by strength, not hard-coded:

| Agent | Where it works | Typical responsibilities |
|---|---|---|
| **Claude Code** | In the repository | Research synthesis, claim checking, editorial guidelines, storyboards, documentation, operating Magnific Spaces, independent verification |
| **OpenAI Codex** | In the repository | Rendering engineering, asset pipelines, packaging; generation access limited to free tools |
| **Research subagents** | In the repository | Bounded evidence gathering and measurement tasks; they return findings, not decisions |
| **ChatGPT** | Outside, with the director | Creative development, script refinement, visual direction, exact generation prompts, quality review |
| **Instinct** | Outside: an external AI agent on its own cloud computer, directed through chat | Receives assets, narration and detailed assembly instructions. Prepares assets, composites, animates, syncs to narration, designs sound and renders the final video. |
| **Owner / director** | Everywhere | Creative direction, all approvals, all paid authorisations |

External agents don't edit the repository. They receive hashed handover packages and return renders, which go through owner review.

### Coordination protocol ✅

- **One editor per checkout.** An agent claims an edit lock in the shared handover file before editing. Parallel work happens in a separate Git worktree, with its owner, path, branch and purpose recorded.
- **Resumable by design.** The active handover records the checkpoint, next action, blocker, changed files, failed attempts and running jobs. Any agent, or a fresh session, can resume from the files alone.
- **Progressive context loading.** An agent starts from Git state, the active handover and the top of the project state, then opens only the decisions and task files it needs. This keeps agent usage proportional to the task.
- **Labelled findings.** Reports separate verified facts, observations, assumptions and recommendations, so owner decisions rest on evidence rather than agent confidence.
- **Independent verification.** The agent that produces work can't change its own acceptance criteria or spending limits.

## Rendering

**Internal engines versus the current ZANSHIN workflow.** AnimeFilmStudio has its own tested rendering engines, listed below. The published ZANSHIN episode was assembled and rendered by Instinct, the external agent, using AnimeFilmStudio's handover packages. The internal engines are proven on internal films and fixtures, and they remain available as an in-house alternative.

| Component | Technology | Role | Status |
|---|---|---|---|
| Composition studio | Remotion (React and TypeScript) | Studio compositions, animatics, text-matte passes | ✅ |
| Episode renderer | Python (NumPy, Pillow), FFmpeg | Compiles an authored edit and the storyboard events into a frame manifest, then renders picture and text matte | ✅ |
| Timing source | One `timing.json` per film | Drives picture, audio, checks and measurement from one place | ✅ |
| Alignment | Whisper word timestamps, manually reviewed | Binds visual events to spoken words; the audio is fingerprinted with SHA-256 | ✅ |
| Gates | Node.js scripts with no dependencies | Pacing, readability, text exposure, contrast | ✅ |

## Provider boundary

Generation services sit behind a single boundary:

- **Spend guard** ✅: a pre-tool-use hook that classifies every generation tool call an agent makes. Free tools pass, and paid or unclassified tools require explicit owner confirmation. Direct API routes that would bypass the guard are denied. Internal errors fail closed.
- **Guard scope:** the guard controls supported agent-mediated routes only. It does not control manual web-app actions or external platforms and agents.
- **Budget-capped client** 🧪: estimates every paid call before sending it, refuses calls that would exceed the approved budget, logs the actual cost to the shared ledger, caches identical requests and retries within bounds.
- **Providers used today**: Magnific (Spaces and MCP) for illustrations and visual assets; ElevenLabs for narration (run by the director); local Whisper and FFmpeg; Gemini (client built, billing paused).

Everything downstream of the boundary consumes plain files: PNG assets with alpha, WAV masters, JSON timing. A new provider therefore needs no change to the renderer or the gates. See [integration opportunities](INTEGRATIONS.md).
