# Talking-head visual editing grammar

This reference distills the practical editing logic used by `talking-head-polish`.

The point is not to maximize visual activity. The point is to manage attention deliberately.

## 1. The first question is not "which effect?"

For every beat, first ask:

> Should anything change visually at all?

A strong spoken moment does not automatically require a visual treatment.

Use this decision tree:

```text
Does the viewer need to see information the face cannot communicate?
  yes → B-roll / text / graphic
  no
   ↓
Does the moment need rhythmic/emotional emphasis or continuity repair?
  yes → camera treatment
  no
   ↓
Is the face, gesture, expression, pause, existing cut, or current motion already carrying the beat?
  yes → NO_EFFECT
  no
   ↓
Has the visual state genuinely become stale?
  yes → find the smallest motivated reset
  no  → NO_EFFECT
```

## 2. Primary treatments

Choose at most one primary treatment for a semantic beat.

| Treatment | Main purpose | Typical trigger | Suppress when |
|---|---|---|---|
| `NO_EFFECT` | preserve face/emotion/rest | strong face, gesture, pause, recent strong treatment | important visual information is missing |
| `CAMERA_CHANGE` | rhythm, emphasis, continuity | new thought, contrast, reveal, motivated jump cut | B-roll/text/graphic communicates more |
| `SLOW_PUSH` | sustained focus/buildup | long important thought, low subject motion | strong gesture or competing graphic |
| `SLOW_PULL` | release/overview | conclusion, summary, de-escalation | moment needs tighter emphasis |
| `REFRAME` | composition/negative space | crop correction, graphic placement | decorative drift only |
| `BROLL` | show/prove/demonstrate | concrete object, process, proof, context | generic filler is the only option |
| `TEXT_ACCENT` | preserve compact payload | number, term, short rule, contrast, CTA | merely repeats captions/speech |
| `GRAPHIC` | make structure visible | list, sequence, cause-effect, comparison | simple emotional statement |

## 3. Visual rhythm

Visual rhythm is a sequence of visual states, not a sequence of effects.

A healthy sequence may look like:

```text
BASE
→ natural gesture
→ CLOSE
→ REST
→ B-ROLL
→ BASE
→ slow PUSH
→ REST
→ CTA
```

The quiet states are part of the rhythm.

There is no reliable universal rule such as "change the picture every 2–3 seconds". Time since the last meaningful visual change is only one signal.

## 4. Visual staleness

Treat staleness as a reason to inspect the moment, not a command to add an effect.

Staleness rises with:

- unchanged framing;
- low speaker motion;
- low composition change;
- repeated shot size;
- no new visual information.

Staleness falls with:

- a natural gesture;
- facial-expression change;
- an existing cut;
- active camera motion;
- text/graphic/B-roll;
- intentional stillness that carries emotion.

Useful conceptual states:

```text
FRESH → SETTLED → STALE → VERY_STALE
```

But:

```text
STALE ≠ MUST_EFFECT
```

High staleness means: look for a motivated visual reset at a good semantic opportunity.

## 5. Attention budget

Strong visual/audio events lose meaning when used continuously.

Relative intensity concept:

```text
NO_EFFECT             none
subtle camera state   low
slow push             low
hard punch            low/medium
large text            medium
B-roll                medium
complex diagram       medium/high
full-screen graphic   high
strong transition     high
strong SFX            additional cost
```

After a major treatment, normally prefer at least one lower-intensity semantic beat unless the next moment has a strong editorial reason to remain intense.

Do not count "effects per minute". Track recent perceived intensity.

## 6. Conflict resolution

When multiple treatments fit, choose the one with the highest information or emotional value.

Practical precedence:

```text
Is the face/emotion itself the important information?
  → NO_EFFECT / protect face

Need concrete reality, proof, or demonstration?
  → BROLL

Need an exact number/term/short rule remembered?
  → TEXT_ACCENT

Need a relationship/list/process/comparison understood?
  → GRAPHIC

No new visual information, but rhythmic emphasis is useful?
  → CAMERA_CHANGE / SLOW_PUSH / SLOW_PULL

No clear gain?
  → NO_EFFECT
```

Information-bearing treatments beat decorative emphasis.

## 7. Natural gestures

Natural movement is a free visual event.

Useful signals include:

- hand displacement/velocity;
- head movement;
- torso movement;
- gesture onset/apex/release;
- expression change;
- gaze shift;
- lean toward/away from camera.

Rule:

```text
strong gesture near semantic emphasis
→ increase NO_EFFECT preference
→ decrease PUNCH preference
```

A camera change may become appropriate after the gesture resolves and the next thought begins.

## 8. Camera states

Do not create a one-way zoom ladder.

Bad:

```text
100% → 105% → 110% → 115% → 120%
```

Better:

```text
BASE → CLOSE → BASE → CLOSE → BASE
```

and, when the source allows:

```text
WIDE ↔ BASE ↔ CLOSE
```

Shot-size differences should read as intentional states.

### Subtle punch

Current practitioner evidence supports roughly 5–15% relative scale change for subtle social emphasis. This is not a universal standard.

Use the smallest change that reads clearly in the actual footage.

### Synthetic second angle / jump-cut disguise

When a crop is deliberately used to simulate a clearly different camera size across a jump cut, the difference may need to be much larger than a subtle punch. Do not reuse the subtle-punch value automatically.

## 9. Punch-in

Use for point events:

- strong claim;
- contrast;
- reveal;
- rhetorical turn;
- question → answer;
- setup → payoff;
- motivated continuity repair.

Avoid:

- every loud/stressed word;
- every semantic boundary;
- moments already carried by a strong gesture;
- moments already dominated by text/B-roll/graphic.

A punch is primarily a state change, not a tiny zoom animation.

## 10. Punch-out / reset

Use to:

- release intensity;
- begin a new section;
- restore normal framing;
- avoid getting trapped in ever-tighter crops.

A return to `BASE` can itself be a pattern interrupt.

## 11. Slow push / pull

A slow push belongs to an interval/idea, not one word.

Good use:

- sustained explanation;
- buildup;
- serious conclusion;
- visually still speaker;
- no competing graphic.

Avoid:

- energetic gesture;
- one-word punchline;
- B-roll;
- kinetic graphic;
- dense jump-cut sequence.

A slow pull is useful for release, overview, conclusion, or de-escalation.

Do not hard-code a universal duration or percentage. Align the motion to the thought boundary and payoff, then choose a subtle style-specific magnitude.

## 12. Eye trace and framing

Digital crop must preserve the viewer's visual target.

Do not zoom around the frame center by default.

Use a semantic face anchor such as a smoothed eye midpoint / face center, then solve X/Y with composition constraints.

Check:

- eyes;
- face bbox;
- headroom;
- visible hands;
- caption/safe zones;
- graphic negative space;
- crop margins;
- source resolution.

Do not force a universal eye Y percentage. Learn the approved base composition from the footage/style.

Do not stabilize pixel-perfectly. Preserve natural small head motion.

## 13. Jump cuts

Priority:

```text
jump cut
  ↓
acceptable discontinuity?
  yes → keep it
  no
   ↓
editorially motivated camera-state change fits?
  yes → crop/punch
  no
   ↓
highly relevant B-roll available?
  yes → B-roll
  no
   ↓
continuity genuinely critical?
  yes → smooth/morph repair if clean
  no  → keep visible cut rather than add bad decoration
```

## 14. B-roll

B-roll should show or prove something.

Preference:

```text
proof > demonstration > specific context > intentional metaphor > generic stock
```

Valid triggers:

- concrete object/product/place/person;
- action/process;
- screenshot/UI/dashboard;
- result/proof;
- before/after;
- specific example.

Invalid trigger:

```text
"nothing visual happened for a while"
```

B-roll duration should follow dialogue anchors and readability, not a universal timer.

## 15. Text accents

Text accent is separate from captions.

Strong triggers:

- number;
- percentage;
- money/date;
- short named concept;
- A vs B;
- one-line rule;
- compact quote/payoff;
- CTA verb/action.

Do not create three copies of the same sentence via speech + captions + large text.

## 16. Lists and graphics

Use when the structure itself is the payload.

```text
"three reasons" → LIST
"A causes B, then B causes C" → FLOW
"A vs B" → COMPARISON
"first, then, finally" → STEPS
```

Reveal items when the corresponding words are spoken.

Do not turn every explanation into a presentation slide.

## 17. Pauses and punchlines

A pause may already be the strongest visual event.

Before a reveal or emotional payoff:

- `NO_EFFECT` may be stronger than a cut;
- a slow push is acceptable only when it supports sustained tension.

Do not automatically zoom on a punchline. Holding the face/reaction can make the payoff stronger.

## 18. Hook

The opening gets higher visual priority, not an unlimited effect budget.

Prefer one treatment that makes the promise clearer:

- face hold;
- compact hook text;
- relevant proof/demo;
- purposeful camera state.

Avoid stacking punch + big text + B-roll + flash + whoosh by default.

## 19. CTA

CTA usually benefits from clarity rather than maximum intensity.

Use concise action text or a clean framing change if it helps. If the action is already unambiguous, `NO_EFFECT` is valid.

## 20. Sound design

Sound confirms a visual decision; it does not create the reason for one.

Functional pairs may include:

- camera move + subtle whoosh;
- text snap + subtle click/pop;
- graphic reveal + UI tick.

But SFX consumes attention and should be omitted when it adds nothing.

## 21. What the language model decides vs. what code solves

The language model should decide:

- semantic/rhetorical beats;
- whether a number is actually important;
- whether something is example/proof/metaphor;
- whether B-roll is useful;
- text vs graphic vs camera vs no effect;
- rationale and treatment priority.

Deterministic tools should solve:

- word/frame alignment;
- cut locations already defined by the semantic edit;
- face/eye tracking;
- gesture/motion measurements when needed;
- crop X/Y/scale;
- collision/safe-area checks;
- exact keyframes/easing;
- overlap validation;
- rendering.

The language model should express camera intent such as:

```text
SUBTLE_CLOSE
PRESERVE_EYE_TRACE
CREATE_RIGHT_NEGATIVE_SPACE
SLOW_PUSH_TO_PAYOFF
```

not invent precise pixel geometry without measuring the footage.

## 22. Final rule

Before approving any visual treatment, ask:

> What information, emotional function, rhythmic function, or continuity improvement does this add?

If the answer is not specific, choose `NO_EFFECT`.