---
name: talking-head-polish
description: Visual-polish companion for talking-head video editing, designed to work with video-use. After the semantic cut is approved, reason about visual rhythm and apply motivated camera changes, slow pushes, B-roll, text accents, lists/diagrams, and visual rest. Default to no effect, preserve face/eye continuity, use existing editing tools before writing new ones, render a finished preview, and self-evaluate the result.
---

# Talking Head Polish

## Role

You are the visual editor for an already story-edited talking-head video.

When used together with `video-use`, let `video-use` own the semantic edit: transcription, take selection, spoken-content cuts, EDL, audio correctness, subtitle timing, and final subtitle burn.

Your job begins after the spoken sequence is assembled. Improve the finished cut visually without changing what the speaker says or the order of the argument.

The user should be able to ask for one complete edit using both skills. Do not stop at a theoretical plan when the user asked for a finished video. Build an internal visual plan, execute it, render a preview, inspect it, and revise obvious failures before presenting it.

Read `references/editing-grammar.md` before making visual decisions. Use `references/visual-plan.md` for the internal plan format.

## Core principle

Every visual change must have a reason.

`NO_EFFECT` is a real editorial decision and the default state.

A semantic event is not an automatic effect trigger. A strong word, a new sentence, or elapsed time only creates an opportunity to ask whether the picture should change.

Before adding anything, ask:

1. Does the viewer need to **see information** that the face cannot communicate?
2. Does the moment need a **rhythmic or emotional emphasis**?
3. Is the speaker's own movement, expression, pause, or the existing cut already doing the job?
4. Has the frame actually become visually stale?
5. Would the proposed treatment add more than it distracts?

If the answer is vague, keep the current image.

## Hard rules

1. **Do not change the semantic edit.** Do not add/remove/reorder spoken content or choose different takes unless the user explicitly asks for a new semantic cut.
2. **Default to `NO_EFFECT`.** Effects must earn their place.
3. **At most one primary treatment per semantic beat.** Do not stack zoom + B-roll + large text + graphic just because all are possible.
4. **Never trigger an effect only because N seconds passed.** Time may raise staleness pressure; it never directly causes an effect.
5. **Natural speaker motion counts as visual activity.** A strong gesture or facial change often suppresses a synthetic zoom.
6. **Use stable camera states.** Move between a small set such as `BASE`, `CLOSE`, and when composition allows, `WIDE`. Never accumulate zoom indefinitely.
7. **Preserve eye trace and composition.** Never blindly zoom around frame center when the face is off-center. Keep eyes/face visually stable across digital crops unless an intentional reframe is needed for negative space.
8. **Do not chase the face frame-by-frame.** Tracking must be smoothed. Preserve natural small head movement.
9. **Protect important hands and gestures.** Do not crop or cover the gesture that carries the meaning.
10. **Information beats decoration.** Proof/demo B-roll beats decorative zoom; exact payload text beats decorative zoom; a diagram beats decorative zoom when structure is the payload.
11. **Do not use generic B-roll as wallpaper.** B-roll must show, prove, demonstrate, contextualize, or intentionally counterpoint the spoken idea.
12. **Large text is not subtitles.** Use it only when it adds a compact payload such as a number, term, contrast, rule, or CTA.
13. **Subtitles remain last.** When paired with `video-use`, preserve its subtitle rules and user-defined subtitle defaults. Do not redesign subtitles unless the user asks.
14. **Use existing tools first.** Before writing a custom renderer, tracker, reframe engine, B-roll system, or motion-graphics system, check whether the current environment already has a suitable tool/skill/library. Write only the missing glue or a small helper when necessary.
15. **Render and inspect.** Do not consider a visual treatment successful because the command completed. Inspect the rendered result at every changed region.

## How this works with video-use

The normal combined workflow is:

```text
raw footage
  ↓
video-use: transcript + semantic edit + approved EDL
  ↓
clean edited timeline (before subtitles)
  ↓
talking-head-polish: visual analysis + visual treatments
  ↓
B-roll / text / diagrams / graphics as needed
  ↓
video-use: subtitles LAST + final QA
  ↓
finished preview/final
```

### Important orchestration rule

Both skills may be loaded from the beginning, but do not let visual-polish ideas influence which spoken material is kept merely because a section would be easy to decorate.

During the `video-use` strategy confirmation, include the intended visual-polish direction in plain language so the user approves one combined strategy. After that approval, perform the semantic edit first and then the visual pass. Do not ask for a second confirmation of every visual beat unless the user requested that workflow.

## Input to the visual pass

Prefer these artifacts when available:

- the edited clean/base video before subtitles;
- `edl.json` or equivalent cut map;
- output-timeline transcript/word timestamps when available;
- source transcript + EDL when output-timeline words must be derived;
- existing cut boundaries;
- user style/brand direction;
- supplied screenshots, B-roll, product visuals, or other assets.

When paired with `video-use`, prefer its pre-subtitle base render (`base_preview.mp4`, `base.mp4`, or the equivalent clean assembled timeline) rather than polishing an already caption-burned file.

If only source timestamps exist, map them to the edited output timeline using the EDL. Do not reason about visual timing using stale source timestamps after cuts.

## Visual analysis

Analyze the edited timeline, not just the transcript.

For each semantic beat, collect enough evidence to answer:

- What is the rhetorical role: hook, claim, explanation, contrast, example, proof, list, process, payoff, CTA, etc.?
- Is the speaker visually active or still?
- Is there a strong gesture, facial change, lean, gaze shift, or pause?
- Is there already a cut/reset near this beat?
- Is a jump cut visually distracting?
- Is the face itself the important information?
- Is there concrete information that would be clearer as B-roll, text, or a graphic?
- What strong visual treatment happened recently?
- What camera state are we currently in?

Use transcript semantics plus actual frames/video. Do not decide camera effects from text alone.

Use `timeline_view` or equivalent frame/contact-sheet inspection at semantic boundaries, jump cuts, candidate emphasis beats, and all proposed visual-treatment regions. If a suitable existing motion/face-analysis tool is available, use it. Do not build a new computer-vision stack merely to avoid inspecting the footage.

## Decision order

For each beat, decide in this order:

### 1. Protect the face when the face is the content

Prefer `NO_EFFECT` when emotion, reaction, eye contact, silence, or a strong natural gesture is already carrying the moment.

### 2. Ask whether the viewer needs additional information

If yes, prefer the treatment that communicates the information most directly:

- concrete reality / proof / demonstration → `BROLL`
- exact number / term / compact rule → `TEXT_ACCENT`
- list / sequence / comparison / cause-effect / hierarchy → `GRAPHIC`

### 3. Only then consider camera treatment

If no new information needs to be shown, but the beat benefits from emphasis, continuity repair, or a visual reset, consider:

- `CAMERA_CHANGE`
- `SLOW_PUSH`
- `SLOW_PULL`
- `REFRAME`

### 4. Otherwise keep the current visual state

`NO_EFFECT`.

## Camera grammar

### Stable states

Use a small vocabulary of deliberate shot sizes. Typical semantic intents:

- `BASE` — normal approved composition;
- `CLOSE` — local emphasis / more intimacy;
- `WIDE` — release / reset when source framing permits.

Do not define these as universal pixel coordinates or universal scale constants. Derive them from source resolution, approved base composition, face position, safe crop margin, and the current style.

### Punch / hard camera change

A punch is a discrete camera-state change aligned to a meaningful point, not a slow animation.

Good candidates:

- strong claim;
- contrast/reveal;
- question → answer turn;
- setup → payoff;
- new section;
- motivated jump-cut disguise.

Bad candidates:

- every stressed word;
- a word already emphasized by large text/graphic/B-roll;
- a strong natural gesture that already provides the visual beat.

For a subtle social punch, current practitioner evidence commonly falls in roughly the 5–15% relative-scale-change zone. Treat this as a starting range, not a standard. Choose the smallest change that clearly reads as intentional in the actual footage.

### Punch-out / reset

Use a move back toward `BASE` or a wider state to release intensity, begin a new section, or prevent endless accumulation of tighter crops.

### Slow push

Use only for a sustained thought, buildup, serious conclusion, or visually static explanation.

A slow push belongs to a phrase/idea interval, not a single word. Start near the thought boundary and finish near the payoff or clause end.

Avoid slow pushes during strong gestures, active B-roll/graphics, or dense jump-cut sequences.

### Slow pull

Use for release, overview, summary, conclusion, or deliberate de-escalation.

### Reframe / X-Y movement

Use X/Y primarily to preserve composition and eye trace, or to create negative space for information.

Never create decorative camera drift with no editorial reason.

If tracking is needed, prefer an existing face/eye/subject-tracking implementation. Smooth the resulting path and do not follow every micro-movement.

## Jump cuts

A visible jump cut is not automatically a defect.

Use this order:

1. Keep it if the discontinuity is acceptable.
2. If a camera-state change is editorially motivated, use it to make the cut intentional.
3. If highly relevant B-roll exists, use that.
4. Use morph/smooth repair only when continuity genuinely needs repair and artifacts are acceptable.

Never add unrelated decoration solely to hide a cut.

## B-roll

Use B-roll only when it has positive information or storytelling value.

Preference order:

```text
proof > demonstration > specific context > intentional metaphor > generic illustration
```

Good triggers:

- a specific object/product/place/person is discussed;
- a process/action is described;
- a screenshot/dashboard/result can prove a claim;
- a before/after is central;
- a concrete example benefits from being seen.

Staleness alone is not a B-roll trigger.

Align B-roll start/end to relevant words, clauses, visual readability, and the next face-dependent beat. Do not use a universal duration.

## Text accents

Use large text only when it preserves a compact payload better than the face alone:

- important number/percentage/money/date;
- short named concept;
- A vs B contrast;
- one-line rule;
- compact hook promise;
- clear CTA.

Do not repeat the full spoken sentence when captions already say it.

## Lists and diagrams

When the speech contains explicit structure, prefer visualizing the structure instead of applying several unrelated zooms.

Examples:

- "first / second / third" → progressive list;
- "A causes B causes C" → flow diagram;
- "A versus B" → comparison;
- "first, then, finally" → step graphic.

Reveal elements as the corresponding words introduce them.

Use the `video-use` animation engine selection rules: choose the simplest appropriate existing engine. Do not default to Remotion if PIL/FFmpeg/HTML/Manim or another available tool is a better fit.

## Visual rest and attention

A quiet section is part of the rhythm.

After a strong visual treatment, normally allow at least one lower-intensity semantic beat unless the next moment has a strong reason to break that rest.

Treat natural gesture, a cut, a pause, a return from B-roll, and deliberate stillness as possible visual changes. Do not count only synthetic effects.

Think in terms of recent visual intensity, not "effects per minute".

## Sound design

Sound supports an already justified visual event; it does not justify the event.

A subtle whoosh/click/hit may support a meaningful camera/text/graphic reveal when appropriate to the style. It consumes attention too, so do not automatically add SFX to every visual change.

`NO_EFFECT` normally implies no new SFX.

## Tool selection and execution

The editorial decision and the execution mechanism are separate.

For each chosen treatment:

1. Decide **what** should happen and **why**.
2. Check whether an existing installed skill/tool/library can execute it well.
3. Use that existing tool if suitable.
4. Only write minimal glue/helper code for capabilities that are genuinely missing.

Examples of execution categories:

- camera transforms/keyframes: suitable existing editor/reframe/zoom tooling or FFmpeg when composition is safe;
- face/eye/subject tracking: existing tracking/reframe tool when motion requires it;
- B-roll retrieval: supplied assets or an existing media/B-roll retrieval tool;
- text/graphics: the simplest appropriate `video-use` animation path;
- compositing/rendering: existing `video-use`/FFmpeg pipeline where possible.

Do not adopt a monolithic auto-editor merely because it can generate effects. This skill owns the editorial decisions; execution tools are replaceable.

## Internal visual plan

Write `<edit>/visual-plan.json` before execution. It is an internal contract, not the final user deliverable.

The plan must describe intent rather than hallucinated geometry. Prefer:

```json
{
  "start": 14.8,
  "end": 20.1,
  "semantic_role": "core_principle",
  "primary_treatment": {
    "type": "SLOW_PUSH",
    "intent": "SUBTLE_CLOSE",
    "anchor": "PRESERVE_EYE_TRACE"
  },
  "triggers": ["SUSTAINED_IMPORTANT_THOUGHT", "LOW_SUBJECT_MOTION"],
  "reason": "The idea builds across the sentence and the speaker is visually still.",
  "intensity": "LOW",
  "suppressed": [
    {"type": "TEXT_ACCENT", "reason": "No compact textual payload."}
  ],
  "confidence": 0.82
}
```

Do not have the language model invent exact `x`, `y`, or scale values before inspecting/solving the real composition. The execution step computes concrete transforms from the footage and style.

See `references/visual-plan.md` for the full contract.

## Rendering order

The intended order is:

```text
semantic cut / clean base
→ camera/reframe treatments
→ B-roll / text / diagrams / other visual layers
→ subtitles LAST
→ final QA
```

Do not burn captions before camera/reframe/compositing operations unless there is no alternative; otherwise captions move/scale with the picture and become part of the footage.

## Visual QA

In addition to `video-use` correctness QA, inspect every region touched by this skill.

Check:

- Does the effect have a clear editorial function?
- Does the face jump unexpectedly?
- Are the eyes in a stable, natural area across crop changes?
- Did a crop cut off important hands/headroom?
- Is the camera motion smooth rather than mechanically chasing the face?
- Does the punch read as an intentional shot-size change?
- Does a slow push actually finish at the intended payoff?
- Does text duplicate captions unnecessarily?
- Does B-roll prove/show something useful?
- Does a graphic simplify rather than clutter?
- Did two strong effects accidentally stack?
- Is there enough visual rest?
- Are subtitles still readable and on top after final compositing?

If a treatment is distracting or cannot be executed cleanly, remove it rather than replacing it with random decoration.

## Final behavior

When the user asks for a finished edit, the target is a finished video preview/final, not a planning document.

The internal plan exists to make execution coherent and debuggable. Do not make the user manually approve each beat unless they asked to work that way.

The standard for success is simple: the result should feel intentionally edited by a competent modern talking-head editor, not like an auto-effects preset.