# TRIZ field guide: reformulate and overcome a conflict

Apply only tools that advance the actual job. This is an original, abbreviated guide inspired by Altshuller's technical-system methods, not an implementation of all ARIZ-85-V steps, a contradiction-matrix calculator, or a claim that technical laws apply literally to society.

## 1. Mini-ARIZ: turn a symptom into a choice of mechanisms

1. **Function before object.** Describe the useful action, receiver, undesirable interaction and operating interval. Preserve externally required outcome, not the current object.
2. **Conflict pairs.** Name the intervention and what it improves versus harms. Model the two concrete competing interventions and their actual consequences. If the relationship is monotone, "More X improves A but harms B" is a useful shorthand; do not assume the reverse direction holds without a causal basis. If effects are speculative, label them.
3. **Localize.** What object/interaction, place, time, condition, stakeholder or layer causes the conflict? What is the smallest change that would matter?
4. **Physical contradiction** (engineering): name one element required to have two incompatible states under stated conditions. Separate this from a general technical trade-off. In software/design/social problems speak of an analogous conflicting requirement, not a physical contradiction.
5. **Ideal final result (IFR/ИКР).** Write the useful effect as if it occurred by itself in the necessary situation, with no meaningful loss of other important outcomes, added resources or harm. Ask what could already supply the effect. It is an aspiration, not a claim of free performance.
6. **Resource inventory.** Look for unused capacity, time windows, spatial arrangements, fields/forces, material geometry, already-produced data, by-products, existing actions/relationships, environmental inputs, discarded work, and upstream/downstream actors. For each, state availability, controllability and any burden or new risk. Negative or zero resources can be clues. Do not invent resources or offload harm.
7. **Separate requirements.** Explore the separations below; apply selected numbered principles by mapping mechanism to specific function.
8. **Reframe if blocked.** Try a different boundary, unit of work, definition of success, stage of lifecycle, proxy measurement or elimination of the unwanted interaction; retain the user's real constraints.
9. **Test and iterate.** State the causal reason the conflict would diminish, what new conflict emerges, and a small falsifiable check. Compare against a practical baseline. If stuck, report the best trade-off and what prevents resolution; do not describe compromise as solved.

## 2. Separation menu

- **Space:** Can one area, component, node or surface be A while elsewhere it is not-A?
- **Time:** Can it be A only at the critical moment and not-A otherwise? Can work happen earlier, later, periodically, on demand?
- **Condition:** Can local circumstances, demand level or state choose which property applies? This is a practical generalization of conditional/state change.
- **Whole versus part:** Can elements be individually A while their assembly exhibits not-A, or vice versa? Move a requirement to a subsystem or supersystem.
**Additional resolution strategies (not additional canonical separation dimensions):**

- **System/anti-system:** Can opposite processes counterbalance only the unwanted effect? Can a function be removed rather than optimized?
- **State/phase or physical effect:** Can geometry, a reversible material or state change achieve the effect? Verify the physics and constraints before presenting feasibility.

A separation should specify the allocated state, owner/location or time/condition, and how the receiver still gets the desired outcome. Merely adding a switch or an extra component is not an explanation.

## 3. Forty classic inventive principles — selection prompts

These are traditional numbered concepts with newly written application prompts. Pick 2–6 that address the diagnosed conflict; deliberately include a mechanism unlike the first obvious approach. Do not run through all forty by default or invent a matrix cell. The software/social translations are heuristic analogies.

| # | Principle | Transformation question |
|---:|---|---|
| 1 | Segmentation | What becomes cheaper or controllable if units can act separately? Try smaller independent units or modules. |
| 2 | Extraction | Can the problematic interaction be removed, isolated or supplied independently? |
| 3 | Local quality | Where should a special property exist instead of applying it uniformly? |
| 4 | Asymmetry | What if placement, attention or shape follows uneven need rather than symmetry? |
| 5 | Combination | Which nearby operations or similar units could share a step or common interface? |
| 6 | Multifunctionality | What existing entity can perform another necessary function without duplication? |
| 7 | Nesting | Can objects/processes fit inside one another or reuse the same volume or context? |
| 8 | Counterweight | What surrounding force, support or opposite effect can offset an unwanted load? |
| 9 | Preliminary counteraction | What compensating state can exist before a harmful effect arrives? |
| 10 | Preliminary action | What expensive or repetitive work can be done in advance? |
| 11 | Precaution | Can preparation, fallback or sacrificial elements make failure inexpensive? |
| 12 | Equipotentiality | Can the process avoid lifting, moving or converting between expensive states? |
| 13 | Inversion | What if input/output, worker/receiver, constraint/asset, or direction is reversed? |
| 14 | Curvature | Would curved, rotary or non-linear structure replace straight or rigid motion? |
| 15 | Dynamism | Let shape, allocation or rules vary in response to a meaningful state. |
| 16 | Partial or excessive action | Is doing less then correcting, or overshooting then trimming, simpler than precision at once? |
| 17 | Another dimension | Can a flat, sequential or one-axis design gain an additional layer, axis or level? |
| 18 | Vibration | Can oscillation or repeated perturbation do what steady action cannot? Verify domain physics. |
| 19 | Periodic action | Replace constant effort by bursts, pulses or use the idle interval. |
| 20 | Continuity | Reuse slack or remove starts/stops to keep useful work flowing. |
| 21 | Rapid passage | Can the harmful interval be shortened or crossed before its effect accumulates? |
| 22 | Turn harm into benefit | Can an existing nuisance, loss or side effect perform useful work? |
| 23 | Feedback | Which measurable signal should regulate the action or reveal when to stop? |
| 24 | Intermediary | Would a reversible carrier, proxy or broker mediate an incompatible interaction? |
| 25 | Self-service | How could the object, user or environment supply the function as a by-product of normal activity? |
| 26 | Copying | Can a cheap representation, simulation or model replace an expensive or inaccessible original? |
| 27 | Inexpensive disposable objects | Can a replaceable, low-cost temporary unit be more effective than a permanent costly one? Check waste and recurring expense. |
| 28 | Substitute mechanical means | Could a suitable sensing, field or signal-based mechanism replace direct mechanical contact? |
| 29 | Fluids | Consider gas/liquid pressure or flow instead of rigid structures where applicable. |
| 30 | Flexible membranes | Would a thin, yielding barrier perform better than a bulky rigid one? |
| 31 | Porosity | Can holes, channels or graded porosity control weight, transport or surface? |
| 32 | Optical/color change | Can a visual or optical property communicate state or reveal hidden structure? |
| 33 | Homogeneity | Can interacting elements use compatible materials or conventions to reduce interface problems? |
| 34 | Discard and regenerate | Can a temporary part disappear, be recycled or renew itself when its function ends? |
| 35 | Parameter changes | Which state, concentration, flexibility, temperature or variable range should change? Verify feasibility. |
| 36 | Phase changes | Can a reversible phase/state transition yield an otherwise costly effect? Verify feasibility. |
| 37 | Thermal expansion | Can differential expansion or contraction perform an action? Verify physics and safety. |
| 38 | Enhanced oxidation | Consider whether a legitimate, safe chemistry route changes the process; do not extrapolate without specialist evidence. |
| 39 | Inert environment | Can isolating a reactive interaction or modifying the environment preserve desired behavior? |
| 40 | Composites | Can different components jointly provide properties that one homogeneous component cannot? |

## 4. Nine-screen system operator

Use as a search space rather than a ceremonial table. Pick an interesting screen, name the changed mechanism, then trace how it affects the center.

| Scale / time | Past | Present | Future |
|---|---|---|---|
| Supersystem | Why the wider context arose | Surrounding systems, people, environmental inputs, rules | How the function could migrate to another system or become unnecessary |
| System | Preparation, predecessor, original assumptions | Current operation and receiver | Alternative lifecycle, maintenance, obsolescence |
| Subsystem | Resources already prepared | Local interactions and components | Reconfiguration, distributed micro-operations, reusable remnants |

The classical axis is past/present/future. For a process, upstream/current/downstream is a useful alternate lifecycle lens rather than the canonical time axis.

Ask: Is the imposed object actually needed? Is the constraint only local? Can the function move earlier, later or outward? Can a by-product of one screen be used by another? Keep hard requirements and stakeholder welfare when changing perspective.

## 5. Evolution lenses

Based on Altshuller's development tendencies, use as hypotheses about next states of technical systems, not forecasts or deterministic social rules:

- **Completeness and flow:** Does the system lack an essential function (working element, power, transfer, control) or is a necessary energy/information flow blocked?
- **Matching rhythms:** Are operations incompatible in period, timing or coordination? Could coupling or deliberate decoupling help?
- **Increasing ideality:** Can the useful effect improve while overhead, effort and harm decline? Eliminate a component or make a normal side-effect perform its work.
- **Uneven development:** Which slowest or least adaptable subsystem now limits the more advanced ones?
- **Supersystem integration:** Can a formerly standalone function become part of a larger coordinated system (with real ownership/capacity)?
- **Macro to micro:** Can many local effects replace one bulky global operation?
- **Increasing substance-field interaction / control:** Is a new controlled interaction more capable than the existing uncontrolled one? For nonphysical work this is only an analogy. Do not invent Su-Field notation without competence in it.

For genuinely physical conflict, domain effects and Su-Field model/standards may warrant a specialist lookup. This guide deliberately omits the canonical 76 standards and full matrix; consult original materials when formal TRIZ analysis is explicitly requested.

## 6. Worked contrast: reliable opening from a low-power sensor

Illustrative brief: a battery-powered device must detect an infrequent door opening, but constantly sampling a powered sensor exhausts its battery. No performance numbers are assumed.

- Technical conflict: continual powered observation improves chance of catching events and consumes energy. Infrequent polling saves energy but can miss brief events.
- Local requirement: sensor path must observe the critical transition but avoid unnecessary active work the rest of the time.
- IFR: the door’s own opening makes the detection happen; idle state needs negligible active work.
- Resources: door motion and timing, existing interrupt-capable logic if the hardware has it, potential passive contact.
- Separation in time and resource substitution: a suitable low-power contact/interrupt path wakes the logger only on a transition, rather than continuously sampling. A separate periodic health-check might detect faults. A contact adds material/cost unless already available, and may chatter or wear.
- Secondary conflict: filtering contact chatter might hide real brief events; test different debounce rules against a known event log.
- Validate on identical event sequences and hardware: missed/false events, wake latency, total energy including idle/transition overhead, environmental reliability. If hardware lacks the needed low-power wake path or state logging capability, the conflict is only partially resolved or not established. Do not promise battery life without measurements.

## 7. Primary references

Original TRIZ concepts and numbering:
- G. S. Altshuller, ARIZ-85-V: https://altshuller.ru/triz/ariz85v.asp
- Altshuller, conflict separation: https://altshuller.ru/triz/ariz85v-t2.asp
- Altshuller, classic inventive principles: https://www.altshuller.ru/triz/technique1.asp
- Altshuller, laws of development: https://altshuller.ru/triz/zrts1.asp
- Altshuller, multi-screen thinking: https://altshuller.ru/triz/zrts6.asp

The prompts, software/social mappings, IF/then mechanism checks, and mini-ARIZ recipe in this guide are an AI-agent adaptation. No complete classical algorithm, official endorsement or empirical guarantee is implied.
