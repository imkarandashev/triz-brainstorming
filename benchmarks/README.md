# Evaluation

## What has been tested

A small developmental pilot used five task categories: software, scientific concept generation, engineering, open-ended community creativity, and a short physical gift-design brief. Five independent baseline outputs and five skill-assisted outputs were generated in fresh agent contexts under the same respective task constraints. The baseline used ordinary generation without a dedicated brainstorming skill.

A separate reviewer compared anonymized abbreviated answer excerpts, with presentation order varied. This was an extract-based qualitative review, not a fully blinded evaluation of complete transcripts.

| Task category | Preference | Qualification |
| --- | --- | --- |
| Software | TRIZ, narrow | More distinct execution and verification mechanisms; simplicity and feasibility remain open. |
| Science | TRIZ | More sharply controlled hypothesis; competing approach may be easier to execute. |
| Engineering | TRIZ, narrow | Different underlying visual/resource mechanisms; manufacturability not demonstrated. |
| Open creative | Tie | Both converged on essentially the same strongest concept. |
| Short gift brief | TRIZ, narrow | More direct integration of functions; ordinary alternatives could be easier to fabricate. |

Additional post-revision checks exercised short output, fiction, a conflict-solving task, and a constrained scientific proposal. The review found no critical structural defect in the initial skill; revisions clarified Quick mode, artistic scope, uncertainty and resource trade-offs.

**Limitations:**
- Five pairs, one sample per condition and task; no statistical inference.
- Reviewer assessed shortened excerpts; summarization/selection may bias results.
- Domain feasibility, publication-worthiness and real-world novelty were not established by these conversations.
- No direct comparison with Superpowers brainstorming was performed. No claim of superiority over Superpowers is supported.
- External runtime compatibility is not yet verified end-to-end.
- Original private task details are not published; the public replay prompts below are new, comparable-category tasks, not the exact historical pilot prompts.

## Public replay suite

See [prompts.md](prompts.md). The public tasks are intended for new reproducible comparisons, not retrospective validation of the pilot.

### Suggested four-arm protocol

1. **Ordinary control:** no specialized brainstorming skill.
2. **Superpowers:** use its brainstorming workflow.
3. **TRIZ Brainstorming:** use this skill alone.
4. **Combined:** Superpowers for requirements/design alignment, TRIZ for idea search and evaluation.

For each arm, hold model version, reasoning budget, input brief, tooling access, language and final answer length constant. In interactive workflows, predefine the same answers to clarification questions. Repeat independently (e.g. at least 5 samples per arm per task; report the actual count), randomize anonymized full responses and use independent evaluators. Record generation time/tokens if reliably available.

### Score each response

Use a transparent rubric with anchored scores and check hard constraints separately:

- Meaningful originality relative to obvious baselines.
- Diversity of substantive causal mechanisms or expressive concepts.
- Actual user benefit and preservation of constraints.
- Useful resolution of conflicts, or depth of creative reframing.
- Realism/evidence calibration, not confidence or verbosity.
- Testability or appropriate creative prototype/review.

For each dimension: 0 = absent or harmful; 1 = weak; 2 = useful; 3 = strong. Require a brief reason and flag unsupported claims. A serious hard-constraint violation prevents an unqualified win. Compare both quality and cost; report ties and uncertainty. Distinguish evidence-backed observations from subjective preference. Do not infer universal superiority from a handful of prompts.

## How to contribute results

Report the exact prompts, anonymized outputs, model/configuration, tool access, evaluator instructions, raw scores and limitations. Keep sensitive data out of the repository. A reproducible external integration check is also welcome.
