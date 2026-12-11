# AnimeFilmStudio

**A modular, multi-agent production system for narrated animation, with human approval gates, deterministic verification and hard spending safeguards.**

AnimeFilmStudio is the production system behind **[ZANSHIN (残心)](https://www.youtube.com/@ZanshinMind)**, an educational psychology and self-improvement animation channel. Several AI agents share one repository under a written operating protocol. A human director approves every important production stage and every paid generation. Automated checks verify that on-screen text is readable at real viewing speed.

> This repository is a public **project showcase**. It is not an open-source release. The production source code, prompts, research and production logs remain private. The repository also presents **The Midnight Inventor**, a [separate cinematic AI filmmaking project](#the-midnight-inventor-separate-cinematic-project).

## Featured work

| ZANSHIN · made with AnimeFilmStudio | The Midnight Inventor · separate project |
|---|---|
| [![How to Study Less and Remember More (ZANSHIN Episode 1)](https://i.ytimg.com/vi/z3uxS_rHtXA/hqdefault.jpg)](https://youtu.be/z3uxS_rHtXA) | [![The Midnight Inventor: AI Filmmaking Capability Showcase (demonstration reel)](https://i.ytimg.com/vi/wVN_jApsE4g/hqdefault.jpg)](https://youtube.com/shorts/wVN_jApsE4g) |
| **Published episode:** [How to Study Less and Remember More](https://youtu.be/z3uxS_rHtXA) | **Demonstration reel:** [The Midnight Inventor: AI Filmmaking Capability Showcase](https://youtube.com/shorts/wVN_jApsE4g) (19-second YouTube Short) |
| Channel: [youtube.com/@ZanshinMind](https://www.youtube.com/@ZanshinMind) | Four approved test clips from a vertical painterly 3D short, built as a controlled test bed for character consistency, image-to-video acting, camera movement and environmental animation. **[Read the capability study →](cinematic-showcase/README.md)** |

---

## Architecture

![AnimeFilmStudio architecture](assets/architecture.svg)

---

## At a glance

| | |
|---|---|
| **Published output** | ZANSHIN Episode 1: [*How to Study Less and Remember More*](https://youtu.be/z3uxS_rHtXA) |
| **Agents** | Claude Code and OpenAI Codex inside the repository. ChatGPT works with the human director on creative development. Instinct, an external AI agent, handles assembly and the final render. |
| **Internal rendering** | Remotion (React and TypeScript) and a Python frame renderer. Both are tested on internal films and fixtures. The published ZANSHIN episode was rendered by Instinct, not by these engines. |
| **Safeguards** | Owner approval for every paid generation. A code-level spend guard (73/73 self-tests pass) on the supported agent-mediated generation routes. One shared budget and ledger, and a single paid-job lock. |
| **Verification** | Pacing and readability gates, pixel-measured text exposure and contrast, and an evidence log entry for every completed task (74 entries so far) |

### Status legend

Every capability below carries one of these labels:

- ✅ **Verified**: implemented, run and recorded with evidence
- 🧪 **Implemented**: built and working; some paths not yet exercised in production
- 📋 **Planned**: designed or proposed; not built

---

## ZANSHIN: a real published output

**ZANSHIN (残心)**: *Understand your mind. Master yourself.*

**Episode 1: [How to Study Less and Remember More](https://youtu.be/z3uxS_rHtXA)** · Channel: [youtube.com/@ZanshinMind](https://www.youtube.com/@ZanshinMind)

### Who did what

ZANSHIN is made by a human director working with several AI systems. AnimeFilmStudio is the production backbone; it is not the only contributor.

| Contributor | Role in ZANSHIN |
|---|---|
| **AnimeFilmStudio** (this system) | Production architecture, research, editorial guidelines, reference analysis, production planning, documentation, verification and safeguards |
| **Human director, working with ChatGPT** | Creative development, script refinement, visual direction, exact generation prompts and quality review |
| **Claude** | Operating Magnific Spaces and developing the AnimeFilmStudio project |
| **Magnific** | Character-consistent illustrations and supporting visual assets |
| **ElevenLabs** | Narration |
| **Instinct**, an external AI production agent | Asset preparation, compositing, animation, word-level narration sync, sound design and the **final video render** |
| **Human director** | Approval at every important production stage |

No Grok model or agent was used to make ZANSHIN.

### What AnimeFilmStudio contributed to Episode 1

- A claim check that mapped every factual line of the narration to the original research papers
- An editorial playbook and a canonical character reference, reused for every episode
- Production planning, including a timed, machine-readable storyboard of 69 compositions, each with an acceptance criterion
- Portable handover packages for Instinct: timing, reviewed word onsets, reference artwork, acceptance criteria and verification gates, with a hash for every file
- Spend control for agent-run Magnific work through the guard, the budget and the ledger

Episode 2 is in production with the same workflow.

---

## Internal capabilities

These are AnimeFilmStudio's own components. The rendering engines are tested on internal films and fixtures; they are separate from the external workflow used for the published episode.

| Capability | Status | Evidence |
|---|---|---|
| Shared multi-agent operating protocol (locks, worktrees, handover) | ✅ | Used daily by two coding agents on one repository |
| Research with claim checking against primary sources | ✅ | Used for ZANSHIN Episodes 1 and 2 |
| Machine-readable storyboard, asset inventory and consistency check | ✅ | 0 errors required before handover |
| Narration timing and word-level alignment, with an audio fingerprint check | ✅ | The compiler refuses timing corrections if the audio changes |
| Remotion composition studio | ✅ | Internal short films and tests rendered at 1080p |
| Python episode renderer: compile, render, matte, gates | ✅ | Unit tests and acceptance checks pass on fixtures. Not used for the published render. |
| Pre-render pacing and readability gates | ✅ | Pass at 150, 160 and 180 words per minute |
| Post-render text-exposure and contrast measurement | ✅ | Measured from rendered pixels |
| Spend guard for agent-mediated generation routes | ✅ | 73/73 self-tests pass. It covers supported agent tool calls and blocks known bypass routes. It does not control manual actions in web apps or on external platforms. |
| Budget-capped Gemini client (estimate, ledger, cache, retries) | 🧪 | Built and probed; paid path not exercised |
| Automatic contrast enforcement inside the readability gate | 📋 | Contrast is measured, but a person still checks it |
| Grok model or agent integration | 📋 | **Hypothetical.** Nothing is integrated. See [integration opportunities](docs/INTEGRATIONS.md). |

---

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Components, agent roles, coordination protocol and the provider boundary |
| [Production workflow](docs/WORKFLOW.md) | The internal pipeline and the current ZANSHIN workflow |
| [Safeguards](docs/SAFEGUARDS.md) | Approval gates, verification and generation-credit controls |
| [Integration opportunities](docs/INTEGRATIONS.md) | A provider-agnostic design and hypothetical places where Grok could fit |

---

## The Midnight Inventor (separate cinematic project)

> **Separate project.** The Midnight Inventor is not part of AnimeFilmStudio and shares none of its code, pipeline or assets. It has its own references, assets, workflow and workspace.

**The Midnight Inventor** is a 20-second, vertical (9:16), painterly 3D-animated branded short. Nira, a night-shift inventor in an underground workshop, stops for a bowl of pasta. Each shot was designed as a controlled test of what current image and video models can do. The film is in progress.

| Area | Status | Summary |
|---|---|---|
| Reference-guided stills with role-separated references | ✅ | Identity, style and product references; a scene-first, product-second method |
| Image-to-video from approved stills | ✅ | 16 logged single runs; painterly look preserved; silent output |
| Camera movement and foreground parallax | ✅ | Lateral tracking past foreground pipes; gentle push-in |
| Character identity and style consistency | 🟡 | Recognisable across shots by eye; not measured quantitatively |
| Object motion and physical effects | 🟡 | Steam reliable; food physics and prop vibration inconsistent |
| Background animation with relighting | ⏳ | Prepared, not yet tested |

One observation from a single run: describing only the wanted action produced a clean pasta bite, where prompts naming the unwanted outcome had not. This is not evidence of a general advantage.

**[Watch the demonstration reel →](https://youtube.com/shorts/wVN_jApsE4g)** (19 s, four existing approved test clips) · **[Read the full capability study →](cinematic-showcase/README.md)**

The reel is shown publicly with the permission of the featured product's owner. It was made with the image and video models listed in the capability study; **no Grok model was used.**

*Status key for this project: ✅ demonstrated · 🟡 partial or inconsistent · ⏳ planned, untested.*

---

## Design principles

1. **Humans own taste and money.** Agents propose. The director approves concept, script, style, animatic, final cut, publishing and every paid generation.
2. **Evidence before "done".** No task is complete without a recorded command, its output and the resulting file.
3. **Readability is a correctness property.** If viewers can't read a text in time, the cut has failed. Fixes add time or cut content; they never shorten reading time.
4. **Bounded loops.** Plan → execute → test → inspect → fix → retest. After at most three fix attempts, the agent stops and reports the blocker.
5. **Provider-agnostic boundaries.** Assets, timing and checks don't depend on which model or agent produced an image, a clip, a voice or a render.

---

**Author:** [VinsanityPlays](https://github.com/VinsanityPlays)

© 2026 VinsanityPlays. **All rights reserved.** See [NOTICE](NOTICE.md). Product names belong to their respective owners. ZANSHIN, AnimeFilmStudio and The Midnight Inventor are not affiliated with or endorsed by xAI, Anthropic, OpenAI, Magnific, ElevenLabs, Google, Alibaba, Kuaishou or YouTube.
