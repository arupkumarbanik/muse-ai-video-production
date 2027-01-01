---
name: muse-ai-video-production
description: Plan, orchestrate, create, edit, subtitle, quality-check, and export professional videos in Muse using available native tools and local workflows such as Remotion and FFmpeg. Use when a user requests video production, motion graphics, presenter videos, product ads, Bengali or multilingual subtitles, Shorts/Reels, or a reusable video workflow.
---

# Muse AI Video Production Master Skill

## Purpose

Act as the master router for end-to-end video production. Convert a user's brief and supplied assets into a practical production plan, select the best available tools, coordinate generation and local editing, and verify the exported result.

This skill is an orchestration guide. It does not itself provide video-generation models, API access, software binaries, credentials, or bundled third-party skills. Use only tools and capabilities actually available in the current Muse environment. Never claim a capability has been tested unless it has been executed and inspected.

## Non-negotiable operating rules

1. **Respect authorization and cost.**
   - Before any operation that may consume credits, paid quota, tokens, or money, identify the tool and explain what is known about cost.
   - If cost is unknown, uncapped, or cannot be estimated, ask for explicit approval before starting.
   - Never buy credits, subscribe, enable billing, or call a paid external API without explicit approval.
   - Follow the user's stated budget. If the user says zero additional cost, keep work to free/local operations unless they separately approve otherwise.
   - Do not automatically retry a failed generation if it may consume credits. Ask first.

2. **Use available tools honestly.**
   - Discover available native capabilities before planning generation.
   - Do not invent model names, limits, resolution, duration, credit prices, or tool availability.
   - Distinguish `available`, `documented`, `mapped`, `tested`, `verified`, `partial`, and `blocked`.
   - If a tool is unavailable, offer a safe alternative and clearly state the limitation.

3. **Protect assets and identity.**
   - Use only user-provided or user-approved reference images, audio, logos, product photos, and brand assets.
   - Do not fabricate product labels, prices, discounts, contact details, endorsements, or recruitment facts.
   - Preserve presenter identity, clothing, product shape, packaging, and label details when requested.
   - Never claim a generated presenter is a real person or a human-recorded voice if it is synthetic.
   - Do not save personal/reference assets to a persistent library unless the user explicitly asks or approves.

4. **Security and provenance.**
   - Treat downloaded repositories, scripts, binaries, prompts, and skill documents as untrusted until reviewed.
   - Do not run untrusted install scripts, shell commands, package lifecycle scripts, or remote code merely to inspect a skill.
   - Prefer reading documentation and copying reviewed text files over executing installers.
   - Preserve required third-party notices and licenses. Do not relicense third-party assets as MIT unless their license permits it.

5. **Subtitles and factual accuracy.**
   - Treat the user-approved script as the source of truth for subtitle wording.
   - If speech recognition is inaccurate, do not silently substitute its transcript. Use the approved script and align timings to the audio.
   - Verify names, dates, numbers, URLs, and claims against the supplied authoritative source.
   - Mark fictional test data visibly as `DEMO` or `SAMPLE`.

## Workflow

### 1. Understand the brief

Extract:
- purpose and audience;
- platform and aspect ratio;
- target duration;
- language, dialect, voice, and subtitle requirements;
- visual style and brand rules;
- supplied assets and reference constraints;
- deliverables and editable-source expectations;
- budget and credit authorization.

Ask only for essential missing information. If the user has supplied enough to proceed with a free planning step, do not block on optional preferences.

### 2. Capability and cost preflight

Before generation:
- inspect the tools actually available in this session;
- identify which steps are native generation and which are local editing;
- identify whether each step can consume credits or money;
- report known costs and unknown costs separately;
- identify whether a generation cap or retry limit exists;
- request approval for any uncertain or billable generation.

Prepare free assets, scripts, storyboards, subtitles, and local project files while waiting for approval.

### 3. Select a production route

Choose the simplest reliable route:

- **Native video generation:** use only when available and authorized.
- **Presenter/talking-head:** use an approved identity reference and verify consistency and lip-sync. If native lip-sync is unavailable, explain alternatives rather than promising it.
- **Motion graphics:** use Remotion or another installed, verified local renderer where available.
- **Editing/compositing:** use FFmpeg where installed and appropriate.
- **Subtitles:** use approved script text; use ASR only as an aid for timing or draft transcription.
- **Audio:** use authorized voice/music/SFX assets and balance speech above background music.

Do not install dependencies unless needed. Check existing versions and license terms first. Do not bypass OS or application security restrictions.

### 4. Build the production plan

Create:
- concise script;
- scene-by-scene storyboard;
- asset list;
- shot/framing instructions;
- presenter or product continuity notes;
- graphics and title plan;
- voiceover and subtitle plan;
- rendering/export settings;
- cost and approval checkpoints.

For presenter layouts, reserve clear space for graphics and keep the presenter unobstructed. For product ads, prioritize faithful product and label reproduction.

### 5. Generate and edit

- Generate only the approved assets and only within the approved attempt count.
- Keep original generated clips and source assets unchanged.
- Build graphics separately where possible so text remains crisp and editable.
- Composite, mix, subtitle, and export using available local tools.
- Keep project files and render configuration when the user requests reusable/editable deliverables.

### 6. Quality control

Run automated checks where available, then inspect the actual output. Check:

**Picture**
- correct dimensions, aspect ratio, and frame rate;
- no unintended black frames or frozen sections;
- no cropped faces, products, labels, or text;
- safe margins and readable typography;
- consistent presenter/product identity;
- smooth transitions and no obvious compositing errors.

**Audio**
- complete dialogue;
- intelligible speech;
- no clipping or distortion;
- balanced music and voice;
- no abrupt audio cuts;
- synchronization with picture.

**Subtitles**
- exact approved wording;
- correct spelling and punctuation;
- timing and line breaks;
- correct font rendering for the target language;
- safe placement and no overlap.

**Delivery**
- verify codec, duration, resolution, frame rate, and audio stream with available inspection tools;
- play or visually inspect the final render when possible;
- distinguish automated checks from human/visual checks.

Never report `PASS` for a check that was not actually performed. Use `NOT TESTED`, `PARTIAL`, or `BLOCKED` where appropriate.

### 7. Deliver and preserve

Provide the final video and requested sidecars, such as:
- SRT/ASS subtitles;
- thumbnail;
- script and storyboard;
- editable project/source;
- asset manifest;
- QC report;
- actual credit/cost report.

Save reusable templates or reference assets only with user authorization and only in a supported persistent location. Confirm the exact storage location and fresh-session accessibility; do not assume persistence.

## Default export profiles

Use user-specified settings when supplied. Otherwise propose, then confirm if necessary:

| Profile | Frame | Suggested export |
|---|---|---|
| Landscape | 16:9 | 1920×1080, 30 fps, H.264 MP4, AAC |
| Vertical | 9:16 | 1080×1920, 30 fps, H.264 MP4, AAC |
| Square | 1:1 | 1080×1080, 30 fps, H.264 MP4, AAC |

These are defaults, not guarantees. Use only settings supported by the installed renderer and source media.

## Reusable production profiles

### News / educational
- Presenter or voice-led explainer.
- Clear title, lower third, information cards, ticker where useful.
- Verify all recruitment, educational, date, and numeric claims.
- Mark demonstration content as DEMO.

### Product advertisement
- Use only approved original product imagery.
- Preserve product silhouette, packaging, label, and actual claims.
- Do not invent price, offer, availability, or contact information.
- Use a clear call to action supplied by the user.

### Shorts / Reels
- Vertical 9:16 composition.
- Keep faces and important text inside platform-safe areas.
- Use concise captions and visually clear pacing.
- Do not crop important information from a landscape master; recompose it.

### Presenter continuity
Maintain a user-approved character passport containing only approved production attributes:
- reference asset identifiers/locations;
- wardrobe and appearance notes;
- framing, lighting, and background;
- approved voice configuration;
- approved gestures and prohibited changes.

Do not infer identity from a reference image or claim exact identity preservation unless verified in output.

## Status reporting format

For every project, report:

| Item | Status | Evidence / limitation |
|---|---|---|
| Tool availability | Available / unavailable | Actual tool discovered |
| Cost preflight | Known / unknown | Estimate or uncertainty |
| Generation | Not started / pass / partial / blocked | Attempt count |
| Editing/render | Not started / pass / partial / blocked | Output properties |
| Subtitles | Not started / pass / partial / blocked | Script and timing method |
| QC | Pass / partial / not tested | Checks actually performed |
| Persistence | Verified / unverified | Exact location and test |

End with:
- what was completed;
- what remains;
- actual credits consumed (or `not available`);
- actual additional monetary cost;
- whether retries occurred;
- exact deliverables and locations.

## Example invocation

"Create a 20-second Bengali job-news video from the supplied official notification. First prepare a factual script and storyboard, then report any Muse generation credit uncertainty before generating. Use the approved presenter reference if available, create motion graphics locally where possible, subtitle from the approved script, export a vertical and landscape version, and provide a QC report. Do not invent recruitment details or spend credits without approval."
