---
name: triz-brainstorming
description: Use when a user seeks unconventional or particularly inventive ideas, brainstorming beyond obvious alternatives, difficult contradictions or competing constraints, novel exploratory scientific/design/creative concepts, or explicitly requests Altshuller, TRIZ, ARIZ, RTV, ТРИЗ, АРИЗ, РТВ, ИКР, Альтшуллер, or нестандартные идеи.
---

# Altshuller Superpowers — TRIZ Brainstorming

**Core principle:** Change the model of the problem before optimizing the obvious solution. Generate real alternatives to the underlying mechanism, then test and improve them. This is a portable AI-agent adaptation of Altshuller's TRIZ and creative imagination (RTV/РТВ), not the full classical ARIZ or a promise of originality.

## Choose a search depth

Respect the user's explicit mode, time, format and word limit; infer from task complexity otherwise.

| Mode | Work | Output |
|---|---|---|
| **Quick** | Brief model, identify obvious anchor, use at least two distinct transformations; deduplicate. | Usually 3–4 concise mechanisms; skip long analysis and scoring. |
| **Deep** | Model system; conflict/IFR/resources or creative frame; independent search lenses; two targeted generation/critique rounds when fruitful. | Usually 3–6 distinct viable concepts, material trade-offs, strongest non-obvious option and first test. Optional ranking table. |
| **Research** | Deep plus inspect evidence/analogs and counterexamples, model key assumptions, independently critique if tools and permission allow. | Explicit evidence status, testable hypotheses, verification plan, uncertainty; cite actual sources if used. |

**Quick shortcut:** Use one conventional anchor, two distinct operators, a brief constraint/risk check, and only the best candidate for a test when useful. Load a reference selectively if the chosen method needs details; do not make a full worksheet or read every guide for Quick. Skip the second cycle unless the candidate pool is too similar.

Do not expand a simple direct request into a workshop. If a blocking fact would reverse the recommendation, ask one focused question; otherwise label reasonable assumptions and proceed. Use more than one idea only where the brief permits; for a single requested idea, search privately then present the strongest.

## 1. Model the job and break the anchor

Create a compact working model:
- Actual useful effect/experience, for whom, and success indicator.
- Nonnegotiable requirements vs preferences vs assumed constraints. Preserve the first group; test relaxation only as an explicitly labeled alternative.
- Current mechanism, problem location/moment, undesirable effect, dependencies.
- Sketch 2–4 obvious approaches (one in Quick) as a **baseline to beat**. Identify their shared assumption. Keep ordinary options for comparison; they are not automatically innovations.
- Change one question explicitly: what if the artifact, current implementation, stakeholder role, unit of work, or required interaction were different while the useful function remained?

**Route:**
- If improving A predictably worsens B, use the conflict route below.
- If the task is open invention, aesthetic, narrative, or lacks a genuine A/B trade-off, use the creative route. Do not manufacture a physical contradiction.
- Real tasks may benefit from both. Use the actual model, not an arbitrary template.

## 2A. Conflict route — mini-ARIZ

For Deep/Research, read the relevant sections of [TRIZ toolkit](references/triz-toolkit.md); for Quick, consult as needed.

1. State the two directions of the trade-off and what causes them. Distinguish engineering physical contradictions (the same physical element/property needs mutually incompatible values or states under relevant conditions) from analogical conflicting requirements. Locate the conflict in place, time, conditions or system layer.
2. Formulate an ideal final result (IFR/ИКР): useful effect occurs with minimal extra burden and without losing important benefits. Treat it as direction, not achieved fact.
3. Inventory real resources (idle capacity, space, time, geometry, already-produced data, surroundings, by-products, normal activities, useful interactions). Look for a resource the obvious solution wastes. Check availability and who bears the burden.
4. Try separating incompatible properties by time, space, condition or whole/part before accepting global trade-offs.
5. Select relevant inventive principles and apply them to the concrete conflict. Include at least one changed boundary or unit of work; use the nine-screen system operator or evolution lenses if stuck. Explain the new causal mechanism instead of citing principle numbers as the solution.

If no resolution emerges, show the unavoidable trade-off and its reason rather than falsely promising a cost-free answer. Full ARIZ, Su-Field and 76 standards require additional specialist source work.

## 2B. Creative route — directed imagination

For Deep/Research, read relevant sections of [Creative toolkit](references/creative-toolkit.md); for Quick, consult as needed.

Identify the intended experience/benefit and existing constraints; contrast the conventional assumption with alternatives. Use RVS (size/time/cost extremes), fantogram (crossed transformations), golden fish (extract a realizable function from a fantastic concept), local collective behavior, an inversion, or a mapped cross-domain mechanism. Pick operators that alter different things (function/actor, medium, interaction, system boundary, evidence/effect, timing), not simply packaging.

For artistic, literary and fictional requests, a distinct expressive effect, narrative structure or interpretation may itself be the goal. Respect the user’s genre and fictional coherence; real-world feasibility is necessary only for concepts intended to operate in the real world.

Produce a deliberately surprising candidate before practicality critique. Extract the useful mechanism from unrealistic imagery and repair it against the real brief; do not propose fantasy as a working solution. Where the user asks for only feasible ideas, include only repaired or viable candidates in the output.

## 3. Generate, compare and escape sameness

Diverge before ranking. For Quick, two or more contrasting mechanisms are enough; for Deep/Research, use at least three search lenses when meaningful, e.g.:

| Lens | Required question |
|---|---|
| Separation / redesign | Which interaction, unit, time, location or state actually needs to change? |
| Ideality / resources | Can a normal action or wasted resource produce the desired effect? |
| Boundary / analogy | What comparable mechanism works at another scale, in another domain or with another actor? |
| Directed imagination | What extreme or inverted version preserves the function, and what non-fantastic substitute enables it? |

For practical candidates, identify **resource → mechanism → useful effect**. For artistic/literary work, identify the expressive choice → intended audience experience, and what meaningfully distinguishes it. Different names, interfaces and minor configurations with the same practical mechanism count as one family; expressive differences can be substantive when form or aesthetic effect is the function. Merge them. If all concepts look like the conventional baseline, run one more distinct lens before answering.

For research, treat existing work as baseline ideas and seek a new testable relation or causal discriminator, including negative-result value. Do not assume literature gaps without checking. For software, distinguish computational work from the user-visible function; preserve correctness, security and fairness when moving work elsewhere.

## 4. Critique, synthesize, and revisit

For Deep/Research or scoring, use relevant sections of [Evaluation protocol](references/evaluation.md). In Quick, just screen constraints and material uncertainty, and choose a first check if requested.

After divergence:
1. Screen for hard constraints, safety and necessary resources; distinguish plausible from verified. Explicitly label any key unknown, displaced burden or new risk. Protect useful surprising mechanisms by repairing them, not by ignoring constraints.
2. Compare each promising option with a credible simple baseline; the baseline can win. For Deep/Research, compare both sides of the original conflict at the same system boundary and workload, then label the result as resolved, partial improvement, burden shifted, or not established. A proxy must still meet the original success indicator. In Deep/Research, identify the mechanism's limiting assumption, one plausible failure, and a cheap discriminating experiment or appropriate artistic/readership check; don't impose scientific measurement on art.
3. In Deep/Research, make a **second pass**: pick a valuable failure or secondary conflict, rerun a targeted operator, or combine complementary candidates. Keep the integrated idea only if it removes a limitation or simplifies the mechanism. Record what improved, not just another feature list.
4. Stop when added rounds produce no distinct useful mechanism, budget/time is reached, or a necessary observation is unavailable. Give a clear next check. No infinite loops.

Choose practical and higher-upside concepts where useful; don't force users to adopt a moonshot. When ranking helps, use rough points out of 100: originality 25, conflict resolution (or depth of reframing for open creative tasks) 25, user benefit 20, feasibility 15, simplicity/resources 10, future potential 5. These are default weights. If the user prioritizes different trade-offs, explain any reweighting before comparison. Separate evidence/readiness from merit. Scores are judgment calls; no false precision or averaging away a hard violation. See evaluation anchors. Ratings are optional in Quick and subordinate to requested format.

In every mode, verify material claims when reliable evidence is required (especially physical feasibility, safety or other high-stakes facts); otherwise mark the concrete uncertain mechanism and what to check.

**Research:** Use relevant allowed tools and primary/reliable sources for prior art, facts, mechanisms and counterexamples. State if novelty could not be checked. If permitted and worthwhile, use independent agents for distinct lenses plus an independent critic, not shared early answers; otherwise do separate passes yourself. Never claim agents were used if they were not, never start paid external calls without authorization.

## 5. Deliver useful ideas, not a process transcript

Answer in the user's language. Honor their requested length, format and number of ideas. Prefer:
- One short decisive insight or reframed challenge (omit if format strictly excludes it).
- Distinct named concepts, **how they work**, why they fit the constraint, and an important trade-off/unknown where needed.
- Best candidate(s) and reason, with an immediate falsifiable test if requested or decision-relevant.
- In Deep/Research, a short visible indication of how a candidate was improved by critique or cross-mechanism synthesis, plus evidence status; include scoring only if it helps.

Avoid literature claims, guarantees, long lists of principle names, forced TRIZ terminology, fictitious benchmarks, or revealing hidden deliberation. A practical brief is not an excuse for unimaginative advice; a creative brief is not an excuse to abandon practical constraints.

## Work with other skills

This skill stands alone and needs no external API. If Superpowers brainstorming is active, use its user-alignment/design process to establish the brief and make decisions; use this skill's divergent and evaluative methods to supply stronger alternatives, not another parallel approval process. Do not override other skill gates, permission rules, or safety requirements. If the user only asks for ideas, do not implement changes. If they request implementation, hand off the chosen design and test criteria to the appropriate planning/development workflow.

## Quick reference: diagnose the common failure

| Failure | Corrective action |
|---|---|
| "More ideas" are renamed instances of one mechanism | Compare resource/mechanism/effect fingerprints; replace one via a different operator. |
| Only a compromise | Localize conflict and try separating requirements; acknowledge remaining trade-off honestly. |
| Huge speculative concept, no path | Isolate its useful function with golden fish and substitute a real resource. |
| Technically clever but useless | Return to actual receiver, useful function and success condition. |
| Everything looks feasible because costs moved | Trace burdens and secondary contradictions across actors, layers and time. |
| Research idea claimed novel from memory | State unverified novelty; look for synonyms, prior art, controls and falsification. |
| Long analysis for a small request | Quick: preserve operator diversity, shorten explanation; obey requested count/length. |
