# Visual plan contract

`visual-plan.json` is an internal execution contract between editorial reasoning and the tools that perform the edit.

It is not the user-facing deliverable. If the user asked for a finished video, continue from the plan to rendering and QA.

## Principles

1. Plan the **intent**, not guessed pixel geometry.
2. Use output-timeline time, never stale source time after semantic cuts.
3. Each semantic beat has at most one primary treatment.
4. `NO_EFFECT` must be representable explicitly.
5. Record suppressed alternatives when they are plausible; this makes bad decisions debuggable.
6. Exact frames, crop coordinates, tracking paths, keyframes, and collision checks belong to execution tools.

## Recommended structure

```json
{
  "version": 1,
  "source": "edit/base_preview.mp4",
  "timeline_duration_s": 90.5,
  "style": {
    "description": "clean modern talking-head",
    "camera_energy": "restrained",
    "graphic_density": "low",
    "broll_density": "low",
    "sfx_density": "low"
  },
  "global_rules": {
    "default_treatment": "NO_EFFECT",
    "max_primary_treatments_per_beat": 1,
    "timer_only_effects_forbidden": true,
    "preserve_eye_trace": true,
    "prefer_information_over_decoration": true,
    "subtitles_last": true
  },
  "beats": []
}
```

## Beat object

```json
{
  "id": "beat_07",
  "start": 14.8,
  "end": 20.1,
  "semantic_role": "core_principle",
  "quote": "...",
  "signals": {
    "semantic_emphasis": "high",
    "subject_motion": "low",
    "face_salience": "medium",
    "jump_cut": false,
    "recent_visual_intensity": "low",
    "visual_staleness": "settled"
  },
  "primary_treatment": {
    "type": "SLOW_PUSH",
    "intent": "SUBTLE_CLOSE",
    "anchor": "PRESERVE_EYE_TRACE",
    "preferred_start_anchor": "thought_start",
    "preferred_end_anchor": "payoff"
  },
  "secondary": [],
  "triggers": [
    "SUSTAINED_IMPORTANT_THOUGHT",
    "LOW_SUBJECT_MOTION"
  ],
  "reason": "The thought builds over the full sentence and the speaker is visually still.",
  "suppressed": [
    {
      "type": "TEXT_ACCENT",
      "reason": "No compact exact payload needs to be read."
    },
    {
      "type": "BROLL",
      "reason": "The sentence is abstract and no proof/demo asset is required."
    }
  ],
  "intensity": "LOW",
  "confidence": 0.82,
  "constraints": [
    "cancel_or_reduce_if_strong_gesture_detected",
    "do_not_crop_hands_if_visible",
    "preserve_eye_trace"
  ],
  "execution": {
    "status": "planned",
    "tool": null,
    "resolved_start": null,
    "resolved_end": null,
    "resolved_parameters": null
  }
}
```

## Allowed primary treatment types

### `NO_EFFECT`

```json
{
  "type": "NO_EFFECT"
}
```

Use explicitly when holding the current state is the editorial choice.

### `CAMERA_CHANGE`

```json
{
  "type": "CAMERA_CHANGE",
  "mode": "PUNCH_IN",
  "from_state": "BASE",
  "to_state": "CLOSE",
  "anchor": "PRESERVE_EYE_TRACE"
}
```

Supported intent modes may include:

- `PUNCH_IN`
- `PUNCH_OUT`
- `RESET_TO_BASE`
- `SECTION_CHANGE`
- `JUMP_CUT_DISGUISE`

### `SLOW_PUSH`

```json
{
  "type": "SLOW_PUSH",
  "intent": "SUBTLE_CLOSE",
  "anchor": "PRESERVE_EYE_TRACE",
  "preferred_start_anchor": "thought_start",
  "preferred_end_anchor": "payoff"
}
```

### `SLOW_PULL`

```json
{
  "type": "SLOW_PULL",
  "intent": "RELEASE_TO_BASE",
  "anchor": "PRESERVE_EYE_TRACE"
}
```

### `REFRAME`

```json
{
  "type": "REFRAME",
  "intent": "CREATE_RIGHT_NEGATIVE_SPACE",
  "anchor": "FACE_LEFT_BALANCED"
}
```

### `BROLL`

```json
{
  "type": "BROLL",
  "purpose": "PROOF",
  "query_or_asset": "actual dashboard showing the claimed result",
  "presentation": "FULL_FRAME",
  "return_condition": "before_next_face_dependent_beat"
}
```

Suggested purposes:

- `PROOF`
- `DEMONSTRATION`
- `SPECIFIC_CONTEXT`
- `PROCESS`
- `BEFORE_AFTER`
- `INTENTIONAL_METAPHOR`

### `TEXT_ACCENT`

```json
{
  "type": "TEXT_ACCENT",
  "purpose": "PAYLOAD_NUMBER",
  "content": "14 DAYS → 3 DAYS",
  "sync_anchor": "spoken_number"
}
```

### `GRAPHIC`

```json
{
  "type": "GRAPHIC",
  "purpose": "SEQUENCE",
  "template_intent": "PROGRESSIVE_STEPS",
  "items": ["Step 1", "Step 2", "Step 3"],
  "reveal_mode": "SYNC_TO_SPOKEN_ITEMS"
}
```

Suggested purposes:

- `LIST`
- `SEQUENCE`
- `FLOW`
- `CAUSE_EFFECT`
- `COMPARISON`
- `HIERARCHY`
- `BEFORE_AFTER`

## Signals

Signals do not directly trigger effects. They are evidence for the decision.

Useful semantic signals:

- `thought_boundary`
- `new_topic`
- `contrast`
- `question`
- `answer`
- `strong_claim`
- `number_payload`
- `definition`
- `list_start`
- `list_item`
- `sequence`
- `cause_effect`
- `comparison`
- `example`
- `proof_claim`
- `summary`
- `punchline`
- `cta`

Useful visual signals:

- `jump_cut_probability`
- `face_salience`
- `subject_motion`
- `gesture_activity`
- `facial_expression_change`
- `current_camera_state`
- `recent_visual_intensity`
- `visual_staleness`
- `hand_visibility`
- `crop_headroom`

Useful asset/context signals:

- `relevant_broll_available`
- `proof_asset_available`
- `screen_recording_available`
- `diagrammability`
- `text_collision_risk`
- `face_collision_risk`
- `hand_collision_risk`

## Timing

The language model may specify semantic anchors and a small preferred window. The executor resolves exact timing.

Example:

```json
{
  "preferred_anchor": {
    "kind": "word",
    "value": "главное"
  },
  "window": {
    "before_ms": 250,
    "after_ms": 150
  }
}
```

The executor should prefer nearby valid points such as:

- word boundary;
- semantic boundary;
- existing cut;
- pause edge;
- gesture release/apex when visually appropriate;
- valid frame boundary.

## Resolved execution data

After a tool executes a treatment, append the actual resolved parameters rather than replacing editorial intent.

Example:

```json
{
  "execution": {
    "status": "rendered",
    "tool": "ffmpeg",
    "resolved_start": 14.833,
    "resolved_end": 20.067,
    "resolved_parameters": {
      "scale_start": 1.02,
      "scale_end": 1.075,
      "anchor_x": 0.51,
      "anchor_y": 0.34,
      "easing": "smooth"
    }
  }
}
```

These values are measurements/results from the footage and renderer, not numbers invented during editorial reasoning.

## Suppressed candidates

Record a suppressed candidate only when it was genuinely plausible.

Good:

```json
{
  "type": "PUNCH_IN",
  "reason": "A strong natural hand gesture already provides the visual emphasis."
}
```

Bad:

```json
{
  "type": "BROLL",
  "reason": "not selected"
}
```

The reason should explain the editorial tradeoff.

## QA state

A rendered beat may optionally record:

```json
{
  "qa": {
    "passed": true,
    "issues": [],
    "notes": "Eye position remains stable and hands stay inside frame."
  }
}
```

If a treatment fails visual QA and cannot be repaired cleanly, prefer removing the treatment and returning to `NO_EFFECT` rather than inventing another effect.