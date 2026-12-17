# TRIZ Brainstorming

An open Agent Skill for directed creativity, inventive problem solving and exploratory research, inspired by Genrich Altshuller's TRIZ and creative imagination (RTV/РТВ).

**Status:** v1.0.0 — initial public release candidate. [Русское описание](README_RU.md).

## Why?

Instead of generating a larger collection of familiar suggestions, change the problem model, search across different mechanisms, and refine candidates against the actual constraints. The skill combines:

- A compact ARIZ-inspired conflict-solving procedure, ideal final result (IFR), resource analysis, separation strategies and the 40 inventive principles.
- Nine-screen thinking, evolution lenses, size/time/cost extremes (RVS), fantograms, golden fish and directed imagination.
- Deliberate mechanism diversity, an optional 100-point heuristic, critique, synthesis and falsifiable first tests.

This is an original AI-oriented adaptation, **not** a full implementation of classical ARIZ, the contradiction matrix or the 76 standards. It is independent of the Superpowers project and does not require that plugin.

## Install

The skill follows the open [Agent Skills](https://agentskills.io/) folder convention. Keep the whole directory, including its relative reference files.

### Codex and OpenCode (including agents launched by Orca)

With Node.js and the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add imkarandashev/triz-brainstorming --skill triz-brainstorming -g -a codex -a opencode
```

Alternatively, copy `skills/triz-brainstorming/` into your user-wide `~/.agents/skills/` directory, or into the target project's `.agents/skills/` directory. For Orca, install it in the runtime and filesystem used by the underlying agent, not in the model provider; separate agent profiles or remote machines may need their own copy.

See [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills) and [OpenCode skills](https://opencode.ai/docs/skills).

### Hermes Agent

Install the single skill from GitHub:

```bash
hermes skills install imkarandashev/triz-brainstorming/skills/triz-brainstorming
```

Or register the repository as a custom skill source:

```bash
hermes skills tap add imkarandashev/triz-brainstorming
hermes skills install imkarandashev/triz-brainstorming/triz-brainstorming
```

Then invoke `/triz-brainstorming` in Hermes or ask naturally. See [Hermes skills documentation](https://hermesagent.com/docs/user-guide/features/skills). Use the installation and discovery mechanisms supported by your installed version; if necessary, manually copy the directory into its skill location.

### ChatGPT and other agents

Install or import the skill folder through the available skill mechanism. For a tool without native Agent Skills discovery, explicitly instruct the agent to read the skill's `SKILL.md` and referenced files. Native discovery, tool permissions and update behavior vary by runtime.

**Compatibility note:** the skill was evaluated in ChatGPT agents. The external install commands follow the respective tools' documented interfaces; they have not yet been end-to-end tested against this newly published repository.

## Use

| Mode | Purpose |
| --- | --- |
| Quick | Fast discovery of genuinely different ideas without a long worksheet. |
| Deep | Conflict analysis, guided divergence, critique, synthesis and a second pass where useful. |
| Research | Deep plus prior-art/evidence checks, falsification and optional independent agents when available and authorized. |

Examples:

> Use triz-brainstorming in Quick mode. Suggest four substantially different uses for an empty community room without buying equipment.

> Use triz-brainstorming in Deep mode. A shared workshop needs to support quiet work and lively collaborative work under fixed space constraints. Find mechanisms that improve both.

> Use triz-brainstorming in Research mode. Generate three falsifiable hypotheses about learning with incomplete sensor measurements, distinguish existing methods from proposed mechanisms, and give cheap experiments.

Use the explicit invocation syntax supported by your agent (e.g. `$triz-brainstorming` in Codex). See [more examples](examples/README.md).

## Evaluation

In a comparison across five tasks (software architecture, research, engineering design, community traditions and gift design), the same AI model generated 15 answers in three modes. Independent AI reviewers scored the anonymized answers for originality, mechanism diversity, constraint fit, realism, problem reframing and testability.

| Mode | Mean quality (/100) | Mean generation time* |
| --- | ---: | ---: |
| Superpowers Brainstorming | 85.75 | 58 s |
| **TRIZ Brainstorming** | **90.75** | 89 s |
| Superpowers + TRIZ | 85.50 | 90 s |

TRIZ outscored Superpowers on four of five tasks, with its largest advantages in problem reframing and diversity of mechanisms.

\* Timing covers two of the five tasks only, from the start of answer preparation to the saved draft; reviewing time is excluded. One response per mode per task and one reviewer per task make this a small exploratory comparison, not proof of universal superiority.

## Source and attribution

Inspired by G. S. Altshuller's original work:
- [ARIZ-85-V](https://altshuller.ru/triz/ariz85v.asp)
- [Inventive principles](https://altshuller.ru/triz/technique1.asp)
- [Technical system development](https://altshuller.ru/triz/zrts1.asp)
- [History of the creative imagination course](https://altshuller.ru/rtv/rtv6.asp)

The practical prompts, examples and AI workflow are original adaptations; the linked works are not redistributed. The skill is not an official product of the Altshuller Foundation, Superpowers, or any named agent vendor.

[MIT License](LICENSE) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)
