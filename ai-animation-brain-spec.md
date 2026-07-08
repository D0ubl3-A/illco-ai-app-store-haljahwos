# AI Animation Brain

## Mission

Build one intelligent AI-animation mission controller that turns a creator's idea into a production-ready animation plan, toolchain, shot queue, risk report, and execution brief without pretending one AI model can do the whole film.

## Success Criteria

- The user can describe an animation goal in plain language.
- The Brain classifies the job as short stylized clip, reusable character animation, background/environment generation, 2D lip-sync, talking-face lip-sync, Blender-centric indie workflow, or Adobe-centric studio workflow.
- The Brain recommends the right hybrid pipeline instead of defaulting to prompt-to-video.
- The Brain creates a shot plan, tool stack, capture requirements, licensing warnings, compute needs, and finishing workflow.
- Every agent result includes a recommendation, risk note, next action, score, and evidence explanation.
- The final answer is a usable production brief, not a research dump.

## Core Product Positioning

AI Animation Brain is a production planner and mission controller for AI-assisted animation. It decides where AI belongs in the pipeline: ideation, styleframes, motion extraction, retargeting, lip-sync, neural rendering, temporal cleanup, or final compositing support.

It does not sell the false promise that one prompt creates a finished animated film. It sells the stronger promise: a reliable hybrid workflow that gets creators from idea to clean execution faster.

## Workstreams

| Workstream | Goal | Primary output |
|---|---|---|
| Intent Classifier | Understand what kind of animation the user is trying to make. | Project type, constraints, success definition |
| Pipeline Architect | Choose the correct production path. | Toolchain and handoff plan |
| Tool Scout | Match tools to budget, quality, licensing, and control needs. | Recommended stack and rejected alternatives |
| Motion Director | Decide how character motion should be created or captured. | Mocap, retargeting, keyframe, or generated-motion plan |
| Lip-Sync Director | Select deterministic or neural lip-sync workflow. | Dialogue pipeline and mouth/face requirements |
| Scene and Background Director | Decide between generated plates, Blender texture workflows, or neural scene capture. | Environment pipeline |
| Quality Verifier | Check temporal consistency, editability, artifacts, and production risk. | QA checklist and pass/fail gates |
| Licensing Guard | Flag commercial-use risks. | Licensing note and safer alternatives |
| Compute Planner | Estimate whether local or cloud execution makes sense. | GPU/cloud recommendation |
| Final Producer | Synthesize the accepted reports. | Ready-to-use animation production brief |

## Agent Queue Model

Each task card uses this structure:

```json
{
  "id": "ANIM-001",
  "role": "Pipeline Architect",
  "workstream": "Production Design",
  "instruction": "Choose the best animation workflow for the user's goal.",
  "successCriteria": [
    "Selects one primary workflow",
    "Explains why prompt-only generation is or is not appropriate",
    "Includes toolchain, risk note, and next action"
  ],
  "status": "queued",
  "attempts": 0,
  "result": null,
  "verification": null,
  "score": null
}
```

## Default Agent Tasks

| ID | Agent | Task | Acceptance rule |
|---|---|---|---|
| ANIM-001 | Intent Classifier | Classify the project type, deadline, style, duration, and output target. | Must identify the production lane and missing inputs. |
| ANIM-002 | Pipeline Architect | Pick the workflow: generative clip, mocap-to-rig, 2D lip-sync, neural environment, or hybrid. | Must include why the chosen path is stronger than alternatives. |
| ANIM-003 | Tool Scout | Recommend cloud/open tools from the report. | Must include at least one cloud option and one local/open option when relevant. |
| ANIM-004 | Motion Director | Decide whether to use DeepMotion/Rokoko, keyframes, performance transfer, or generated motion. | Must include capture requirements and cleanup risks. |
| ANIM-005 | Lip-Sync Director | Select Rhubarb, Adobe Character Animator, Wav2Lip-style, or hosted commercial lip-sync. | Must flag Wav2Lip open-model commercial restrictions. |
| ANIM-006 | Scene Director | Choose generated background plates, Dream Textures, Nerfstudio/NeRF, or Gaussian splatting. | Must explain whether camera-movable 3D content is needed. |
| ANIM-007 | Compute Planner | Choose local GPU, cloud-first, or mixed execution. | Must include speed/control/cost tradeoff. |
| ANIM-008 | Quality Verifier | Build the review checklist. | Must cover temporal consistency, identity, pose, camera, texture, lip-sync, and editability. |
| ANIM-009 | Licensing Guard | Identify licensing and commercial-use risk. | Must list risky model/tool categories and safer choices. |
| ANIM-010 | Final Producer | Produce the final production brief. | Must synthesize only accepted task outputs. |

## Execution Loop

1. Start in chat mode and ask for the animation goal.
2. Capture duration, style, character count, output format, deadline, budget, and whether the result must be commercial-safe.
3. Create the task queue.
4. Run bounded agents, default concurrency 4.
5. Buffer completed reports.
6. Verify each report before accepting it.
7. Retry weak or vague reports once.
8. Synthesize the final animation production plan.
9. Export the final brief, shot list, tool stack, risk list, and next-action checklist.

## Conversational Intelligence Loop

The Brain should speak like a production coordinator:

- "Tell me the kind of animation you want, the length, and whether you need reusable characters."
- "This looks like a reusable character-animation job, so I am not going to recommend pure text-to-video."
- "The risky part is lip-sync and temporal consistency. I am splitting those into separate checks."
- "I can run the full plan when you type `run`."

## Live Model Adapter

Use a model boundary with these methods:

```ts
respond(messages, mission, state)
plan(message, mission, state)
review(taskResult, mission, criteria)
synthesize(acceptedReports, mission)
```

Use `OPENAI_API_KEY` only from secure environment configuration. If no key is configured, use deterministic simulated reasoning and clearly label it as offline planning.

## Offline Fallback

Offline mode can still classify the project and produce a useful plan using this rule set:

- Short stylized clip: Firefly, Runway, Luma, Pika, AnimateDiff/ComfyUI, After Effects.
- Reusable character animation: DeepMotion or Rokoko, Blender or Maya, retargeting cleanup, optional Runway/Luma style pass.
- 2D dialogue: Adobe Character Animator or Rhubarb plus compositor.
- Talking-face video: hosted lip-sync or Wav2Lip-style method with licensing review.
- Camera-movable environment: Nerfstudio, NeRF, Gaussian-splatting-style capture, Blender integration.
- Blender indie pipeline: Blender, Dream Textures, ComfyUI/Diffusers, DeepMotion/Rokoko.
- Adobe studio pipeline: Firefly, Photoshop/Illustrator, Character Animator, After Effects, Premiere.

## Verification Rules

Accept an agent report only if it includes:

- Clear recommendation.
- Why it fits the user's animation goal.
- Risk or blocker note.
- Concrete next action.
- Confidence score from 1 to 5.
- Evidence explanation tied to the report.

Reject reports that:

- Recommend prompt-to-video for every use case.
- Ignore licensing.
- Ignore temporal consistency.
- Ignore cleanup and finishing.
- Confuse reusable animation assets with one-off rendered clips.

## Final Synthesis Format

The final output should include:

1. Project classification.
2. Recommended workflow.
3. Tool stack.
4. Shot or asset plan.
5. Capture requirements.
6. Lip-sync plan.
7. Compute plan.
8. Licensing notes.
9. Quality checklist.
10. Next 7 actions.

## Recovery and Resume Policy

- Save mission state after every accepted report.
- Save failed reports with reason and retry count.
- Resume from the last accepted task.
- Never silently accept a failed or blocked agent result.
- If a vendor price, credit model, or license matters for purchase decisions, recheck live official pages before procurement.

## Product Offer

**AI Animation Brain**

**Promise:** Turn any animation idea into the right AI-assisted production workflow.

**Best for:** creators, agencies, music-video teams, indie animators, course builders, and studios testing AI animation without wasting money on the wrong tools.

**Deliverables:**

- Animation production brief.
- Toolchain recommendation.
- Shot workflow.
- Prompt and capture requirements.
- Lip-sync plan.
- Licensing and commercial-use warning.
- Quality-control checklist.
- Next-action execution plan.

**Recommended launch price:** `$497+` for a production plan, `$1,490+` for a managed setup package, `$3,990+` for a full workflow build.
