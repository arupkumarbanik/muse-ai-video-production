# Muse AI Video Production Master Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/Muse-Custom%20Skill-6f42c1)](SKILL.md)

A reusable master skill for planning, orchestrating, producing, editing, subtitling, quality-checking, and exporting professional videos in Muse using the tools actually available in the current environment.

> **Important:** This repository provides an orchestration skill—not a video-generation model, renderer, API service, or bundle of third-party software. Capabilities depend on the tools installed and enabled in your Muse environment.

---

## Table of contents

- [Overview](#overview)
- [What the skill can coordinate](#what-the-skill-can-coordinate)
- [How it works](#how-it-works)
- [Repository contents](#repository-contents)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Production workflow](#production-workflow)
- [Supported production profiles](#supported-production-profiles)
- [Presenter and character continuity](#presenter-and-character-continuity)
- [Subtitles and multilingual production](#subtitles-and-multilingual-production)
- [Editing, motion graphics, and rendering](#editing-motion-graphics-and-rendering)
- [Default export profiles](#default-export-profiles)
- [Quality-control checklist](#quality-control-checklist)
- [Cost, authorization, and safety](#cost-authorization-and-safety)
- [Status and delivery reporting](#status-and-delivery-reporting)
- [Example prompts](#example-prompts)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## Overview

**Muse AI Video Production Master Skill** is a single master skill designed to route video-production requests through the capabilities available in a Muse session.

It helps turn a creative brief and approved source assets into a structured production process:

1. Understand the brief, audience, platform, language, duration, and deliverables.
2. Check available tools, dependencies, authorization, and possible costs.
3. Choose an appropriate native-generation or local-production route.
4. Prepare scripts, storyboards, asset plans, and production settings.
5. Coordinate authorized generation, editing, compositing, audio, and subtitles.
6. Inspect the actual output and report quality-control results honestly.
7. Deliver the requested files and a clear record of what was completed.

The master instructions live in [`SKILL.md`](SKILL.md). Read that file for the authoritative operating rules and workflow.

## What the skill can coordinate

Depending on the tools available in the current Muse environment, the skill can help plan and coordinate:

- Presenter-led videos and talking-head explainers
- News, recruitment, and educational explainers
- Product advertisements and promotional videos
- Motion graphics, title sequences, lower thirds, and information cards
- Short-form vertical videos for Shorts and Reels
- Landscape, square, and vertical video variants
- Bengali and other multilingual subtitle workflows
- Voiceover, music, and sound-effect integration
- Local editing and compositing workflows using tools such as FFmpeg
- Programmatic motion-graphics workflows using Remotion, when installed
- Export verification and production quality-control reports

These are **workflow targets, not guaranteed built-in features**. The skill must first discover what is actually available. It must not claim that a model, integration, renderer, codec, or operation is available or tested without evidence from the current environment.

## How it works

The skill acts as a **production coordinator**. It does not replace the tools that perform generation or rendering.

A typical project moves through the following stages:

| Stage | Purpose | Typical output |
|---|---|---|
| Brief analysis | Understand goals and constraints | Production brief |
| Preflight | Discover tools, cost, and permissions | Capability and cost report |
| Planning | Structure the story and visuals | Script and storyboard |
| Asset preparation | Identify approved media and references | Asset manifest |
| Production | Generate or assemble approved material | Source clips and graphics |
| Post-production | Edit, composite, mix, and subtitle | Edited timeline/render |
| Quality control | Inspect picture, sound, subtitles, and file properties | QC report |
| Delivery | Package final outputs and sidecars | Video and project deliverables |

The skill distinguishes between what is documented, available, attempted, tested, and verified. A planned operation is not the same as a completed operation.

## Repository contents

```text
muse-ai-video-production/
├── README.md       # Project overview, setup, workflows, and examples
├── SKILL.md        # Main Muse skill instructions
├── LICENSE         # MIT license for original repository files
└── SECURITY.md     # Security reporting guidance
```

`SKILL.md` is the source of truth for the skill's operational behavior. This README explains the project and how to use it.

## Installation

The exact custom-skill directory depends on your Muse installation.

1. Clone or download this repository.
2. Locate the custom skills directory documented by your Muse environment.
3. Copy the `muse-ai-video-production` skill folder into that directory.
4. Confirm that `SKILL.md` is directly inside the skill folder.
5. Start a fresh Muse conversation or reload skills if your environment requires it.
6. Ask Muse to find the video-production skill and summarize its cost and authorization rules before starting a production task.

### Clone the repository

```bash
git clone https://github.com/arupkumarbanik/muse-ai-video-production.git
```

Then copy the repository folder to the custom-skill location supported by your Muse setup.

> There is intentionally no universal installation path or installer command in this README. Use the path documented for your own Muse environment. Do not run an unverified installer simply to install this skill.

## Getting started

After installation, try a planning-first request:

```text
Find the Muse AI Video Production Master Skill.

I want to create a 30-second Bengali educational explainer.
First analyze my brief and prepare a script, storyboard, asset list,
subtitle plan, and export settings.

Before any generation or paid operation:
- identify the tools that are actually available;
- explain known and unknown costs;
- ask for approval if an operation may consume credits or money.

Do not generate anything until the plan and any required approvals are clear.
```

For a first run, ask Muse to identify the skill and summarize its key rules. This helps confirm that the correct skill was loaded.

## Production workflow

### 1. Understand the brief

The skill extracts the information needed to plan a production:

- Purpose, topic, and intended audience
- Distribution platform and aspect ratio
- Target duration and pacing
- Language, dialect, voice, and subtitle requirements
- Visual style, branding, and references
- Supplied images, video, audio, logos, and product assets
- Presenter or product continuity constraints
- Required formats and editable-source expectations
- Budget and authorization for credit-consuming operations

Only essential missing details should block progress. A free planning step can usually begin while optional preferences remain undecided.

### 2. Capability and cost preflight

Before generation or other potentially billable work, the skill should:

- Inspect the tools actually available in the current session.
- Separate native generation from local editing and rendering.
- Identify which operations may consume credits, paid quota, tokens, or money.
- Report known costs separately from unknown or unverified costs.
- Identify generation caps and retry limitations when documented.
- Ask for explicit approval when cost is unknown or an operation may be billable.

Scripts, storyboards, subtitle drafts, and other non-billable planning work can be prepared while waiting for approval.

### 3. Select a production route

Choose the simplest reliable route supported by the environment:

| Production need | Possible route | Required check |
|---|---|---|
| Generated video | Native video-generation capability | Availability, cost, limits, and approval |
| Presenter/talking head | Approved presenter reference and available generation/lip-sync tools | Identity, consent, consistency, and lip-sync |
| Motion graphics | Remotion or another installed renderer | Installation, version, and license |
| Editing/compositing | FFmpeg or an installed editor | Availability, supported codecs, and commands |
| Subtitles | Approved script plus subtitle/timing workflow | Wording, timing, font, and language rendering |
| Audio | Authorized voice, music, and SFX assets | Rights, intelligibility, and mix balance |

Do not install dependencies unless they are necessary. Check existing versions and license terms first.

### 4. Build the production plan

A useful production plan includes:

- Final or draft script
- Scene-by-scene storyboard
- Shot and framing instructions
- Asset list and source references
- Presenter or product continuity notes
- Titles, lower thirds, and graphics plan
- Voiceover, music, and sound-effect plan
- Subtitle language and timing plan
- Render and export settings
- Cost and approval checkpoints

For presenter-led layouts, reserve clear space for titles and graphics. For product advertisements, prioritize faithful reproduction of the approved product and packaging.

### 5. Generate and edit

Once the plan and required approvals are in place:

- Generate only approved assets and stay within the approved attempt count.
- Preserve original source media and generated clips.
- Build text and graphics separately where practical so they remain sharp and editable.
- Composite, edit, mix, subtitle, and export using tools that are actually available.
- Preserve project files and render configuration when editable deliverables are requested.

A failed generation must not trigger an automatic paid retry.

### 6. Quality control

Run automated checks where available and inspect the actual exported output. Use the checklist below and record which checks were truly performed.

### 7. Deliver and preserve

Depending on the brief, delivery may include:

- Final video file(s)
- SRT or ASS subtitle files
- Thumbnail or poster image
- Approved script and storyboard
- Editable project or source files
- Asset manifest
- Quality-control report
- Actual credit and cost report

Persistent storage of reusable templates or reference assets requires user authorization. The skill should report the exact storage location and whether access was verified.

## Supported production profiles

These are reusable planning profiles. They do not imply that any particular generation model or tool is bundled with the repository.

### News and educational explainers

Useful for current-affairs explainers, public-information videos, educational content, and recruitment notices.

Recommended structure:

1. Opening title and context
2. Main facts in a clear sequence
3. Supporting information cards or graphics
4. Presenter or voice-led explanation
5. Summary and appropriate closing

Accuracy requirements:

- Verify names, dates, figures, eligibility rules, and claims against authoritative supplied sources.
- Do not invent recruitment details, deadlines, fees, qualifications, or outcomes.
- Label fictional demonstration content clearly as `DEMO` or `SAMPLE`.

### Product advertisements

Use only user-provided or user-approved product and brand assets.

Production priorities:

- Preserve the product's shape, packaging, label, and distinctive details.
- Use only substantiated product claims.
- Do not invent prices, discounts, availability, contact information, or endorsements.
- Use a call to action supplied or approved by the user.
- Inspect the final render for visual distortions and inaccurate packaging text.

### Shorts and Reels

Recommended approach:

- Compose specifically for a vertical 9:16 frame.
- Keep faces, captions, and important graphics inside platform-safe areas.
- Use a concise opening hook and clear visual pacing.
- Keep subtitles readable on mobile screens.
- Recompose landscape footage rather than simply cropping away important content.

### Presenter-led videos

Use an approved reference image or other authorized reference assets when presenter continuity is required.

Plan:

- Presenter framing and screen position
- Background and lighting
- Wardrobe and appearance constraints
- Voice and language configuration
- Gesture and movement direction
- Graphic-safe areas
- Lip-sync and continuity checks

Do not describe a synthetic presenter as a real person or a human-recorded performance. Do not claim exact identity preservation unless the rendered result has actually been inspected and supports that claim.

## Presenter and character continuity

For recurring productions, maintain a user-approved **character passport** containing only approved production attributes:

| Attribute | Example of what to record |
|---|---|
| Reference assets | Approved image or asset identifiers and locations |
| Appearance | User-approved hair, clothing, and styling notes |
| Framing | Camera angle, shot size, and screen position |
| Lighting | Approved lighting direction and intensity |
| Background | Set, backdrop, and visual environment |
| Voice | Approved voice configuration and language |
| Gestures | Approved movement and presentation style |
| Restrictions | Changes that must not be introduced |

The passport is a production aid, not proof of a person's identity. Do not infer sensitive personal attributes from reference media. Do not store reference assets persistently unless the user explicitly authorizes it.

## Subtitles and multilingual production

The user-approved script is the source of truth for subtitle wording.

Recommended workflow:

1. Finalize and approve the script.
2. Confirm the target language, dialect, spelling convention, and punctuation.
3. Use speech recognition only as a draft or timing aid when appropriate.
4. Correct timing against the actual audio.
5. Compare subtitle wording with the approved script.
6. Inspect font rendering, line breaks, safe placement, and synchronization.

For Bengali and other non-Latin scripts, verify that the selected font and renderer support the required characters and shaping. Inspect the exported video—not only the subtitle source file—to catch missing glyphs, broken conjuncts, clipping, or unexpected line wrapping.

Common subtitle sidecar formats include:

- **SRT** — widely supported plain-text subtitle format.
- **ASS/SSA** — supports richer styling and positioning.

The availability of a subtitle format depends on the installed tools and workflow.

## Editing, motion graphics, and rendering

The skill may coordinate local tools such as **FFmpeg** and **Remotion** when they are installed and verified.

### FFmpeg

FFmpeg can be useful for media inspection, transcoding, trimming, audio processing, subtitle integration, and final packaging.

Before relying on it:

- Check whether FFmpeg is installed.
- Inspect the available version and build capabilities.
- Confirm that the required input and output codecs are supported.
- Preserve source media before applying destructive operations.
- Verify the resulting file with an inspection tool.

### Remotion

Remotion can be useful for programmatic, reusable motion graphics and video compositions when the required project environment and dependencies are already available.

Before using it:

- Check the project structure and installed version.
- Review dependency and license requirements.
- Confirm that the environment can render the requested composition.
- Keep editable source and render settings when requested.

Neither FFmpeg nor Remotion is bundled or installed by this repository.

## Default export profiles

Use user-specified settings whenever provided. Otherwise, propose an appropriate profile and confirm it when necessary.

| Profile | Aspect ratio | Suggested dimensions | Suggested frame rate | Suggested output |
|---|---:|---:|---:|---|
| Landscape | 16:9 | 1920 × 1080 | 30 fps | H.264 MP4, AAC audio |
| Vertical | 9:16 | 1080 × 1920 | 30 fps | H.264 MP4, AAC audio |
| Square | 1:1 | 1080 × 1080 | 30 fps | H.264 MP4, AAC audio |

These are suggested defaults, not guarantees or mandatory settings. Use only resolutions, frame rates, codecs, and audio formats supported by the installed renderer and source media. Platform requirements may change.

## Quality-control checklist

A video is not complete merely because a render command finished. Inspect the actual output and report only checks that were performed.

### Picture

- [ ] Correct dimensions and aspect ratio
- [ ] Correct frame rate
- [ ] No unintended black frames or frozen sections
- [ ] No unintended cropping of faces, products, labels, or text
- [ ] Safe margins respected
- [ ] Typography readable at the intended viewing size
- [ ] Presenter and product appearance consistent with approved references
- [ ] Transitions smooth and compositing artifacts absent

### Audio

- [ ] Dialogue complete
- [ ] Speech intelligible
- [ ] No clipping or obvious distortion
- [ ] Voice appropriately balanced above music
- [ ] No abrupt or unintended audio cuts
- [ ] Audio synchronized with picture

### Subtitles

- [ ] Wording matches the approved script
- [ ] Spelling and punctuation checked
- [ ] Timing and line breaks checked
- [ ] Target-language glyphs render correctly
- [ ] Captions remain inside safe areas
- [ ] No overlap with important visuals
- [ ] Subtitle timing synchronized with speech

### Delivery file

- [ ] Codec and container verified
- [ ] Duration verified
- [ ] Resolution and frame rate verified
- [ ] Audio stream verified
- [ ] Final render played or visually inspected when possible
- [ ] Automated checks distinguished from manual/visual checks

Use `NOT TESTED`, `PARTIAL`, or `BLOCKED` when a check cannot be completed. Never report `PASS` without performing the check.

## Cost, authorization, and safety

The following rules are mandatory for this skill:

1. **No unapproved paid work.** Before any operation that may consume credits, paid quota, tokens, or money, explain what is known about its cost.
2. **Unknown cost requires approval.** If cost is unknown, uncapped, or cannot be estimated, ask before starting that operation.
3. **No purchasing or billing changes.** Never buy credits, subscribe, enable billing, or call a paid external API without explicit approval.
4. **Respect the budget.** A zero-additional-cost request means free/local operations only unless the user separately approves otherwise.
5. **No automatic paid retries.** Ask before retrying a failed operation if another attempt may consume credits or money.
6. **Use approved assets.** Use only user-provided or user-approved images, audio, logos, product photos, and brand assets.
7. **Do not fabricate facts.** Never invent prices, discounts, product claims, contact details, endorsements, recruitment facts, or other factual information.
8. **Protect identity and privacy.** Do not claim synthetic media is real or human-recorded. Do not persist personal/reference assets without authorization.
9. **Review untrusted material.** Treat downloaded repositories, scripts, binaries, prompts, and skill documents as untrusted until reviewed.
10. **Respect licenses.** Preserve third-party notices and licenses. Do not assume third-party assets or dependencies are covered by this repository's MIT license.

## Status and delivery reporting

For each project, report the status and evidence in a concise table.

| Item | Possible status | Evidence or limitation |
|---|---|---|
| Tool availability | Available / Unavailable | Tool actually discovered |
| Cost preflight | Known / Unknown | Estimate, documentation, or uncertainty |
| Generation | Not started / Pass / Partial / Blocked | Actual attempt count |
| Editing/render | Not started / Pass / Partial / Blocked | Output properties |
| Subtitles | Not started / Pass / Partial / Blocked | Approved script and timing method |
| Quality control | Pass / Partial / Not tested | Checks actually performed |
| Persistence | Verified / Unverified | Exact location and access test |

End the project report with:

- What was completed
- What remains
- Actual credits consumed, or `not available`
- Actual additional monetary cost
- Whether retries occurred
- Exact deliverables and their locations

Do not estimate actual usage after the fact if reliable usage data is unavailable.

## Example prompts

### Bengali news explainer

```text
Create a 20-second Bengali news explainer from the official notice I provide.

First prepare a factual script and scene-by-scene storyboard.
Verify every date, number, name, and claim against the notice.
Use the approved presenter reference if available.

Before generation, identify the available tools and disclose any
unknown or paid costs. Do not spend credits without my approval.

Use the approved script for Bengali subtitles. Export a vertical
version and provide a quality-control report. Do not invent facts.
```

### Product advertisement

```text
Plan a 30-second product advertisement using only the product
photos, logo, and claims I provide.

Preserve the product's shape, packaging, and label details.
Do not invent prices, discounts, availability, or endorsements.

Prepare the script, storyboard, graphics plan, and export settings
first. Report any paid-generation requirement before proceeding.
```

### Presenter continuity

```text
Create a presenter-led educational video using my approved
reference image and character notes.

Keep the approved appearance, wardrobe, framing, and background
consistent. Tell me which available tools can support generation
and lip-sync. Do not promise exact identity preservation unless
the final output can be inspected.

Prepare the production plan before any billable generation.
```

### Short-form vertical video

```text
Adapt the approved script into a 9:16 short-form video.

Keep the key information and captions inside mobile-safe areas.
Use concise pacing, readable subtitles, and clear visual hierarchy.
Do not crop essential information from the landscape source.

Check the final duration, dimensions, audio, and subtitle rendering.
```

### Zero-additional-cost workflow

```text
Plan and produce this video using only tools and operations that
do not incur additional cost.

Do not use paid APIs, consume generation credits, enable billing,
or perform paid retries. If a required step cannot be completed
without cost, stop at that step and explain the limitation.

Use available local tools only after checking that they are installed.
```

## Troubleshooting

### The skill is not detected

- Confirm that the folder is in the custom-skill directory supported by your Muse installation.
- Confirm that `SKILL.md` is at the root of the skill folder.
- Reload skills or start a fresh conversation if required by your environment.
- Ask Muse to search for `Muse AI Video Production Master Skill`.

### A requested generation tool is unavailable

The skill does not bundle generation models. Ask Muse to list the capabilities actually available in the current session and propose a supported alternative. Do not assume that a tool exists because it is mentioned in an example.

### Cost or credit usage is unclear

Do not start the uncertain operation. Request a cost explanation and explicit user approval first. Continue with planning or other non-billable work where possible.

### Bengali or other language subtitles display incorrectly

Check font availability, Unicode support, shaping, subtitle encoding, and renderer compatibility. Inspect the exported video for missing glyphs, broken character shaping, clipping, and line-wrap problems.

### The render completes but the video looks wrong

Inspect the actual output. Check dimensions, frame rate, codec, audio stream, duration, black frames, cropping, subtitle placement, and synchronization. Report any unchecked item as not tested.

### A generation attempt fails

Record the failure and the attempt count. Do not automatically retry if another attempt may consume credits or money; obtain approval first.

## Limitations

- This repository contains a skill instruction file, not a video-generation engine.
- It does not include proprietary Varg skills, generated presenter images, API credentials, or third-party binaries.
- It does not install FFmpeg, Remotion, or other dependencies.
- Tool availability, generation quality, cost, limits, and export support vary by environment.
- Example export profiles are recommendations, not promises of renderer support.
- A workflow is not considered tested or verified until it has actually been executed and its output inspected.

## Contributing

Contributions that improve clarity, safety, portability, and workflow reliability are welcome.

Before submitting a change:

1. Keep instructions consistent with the actual capabilities and behavior of the skill.
2. Do not add undocumented tool names, prices, limits, or installation paths as facts.
3. Preserve the cost-authorization and asset-protection rules.
4. Keep examples clearly marked as examples.
5. Verify Markdown formatting and internal links.
6. Update this README when the behavior or structure of `SKILL.md` changes.

## Security

Please review [`SECURITY.md`](SECURITY.md) for security reporting guidance.

Do not commit API keys, access tokens, credentials, private user assets, or other secrets to this repository. Treat third-party scripts and downloaded assets as untrusted until reviewed.

## License

This project is distributed under the [MIT License](LICENSE).

The MIT license applies to the original files in this repository. Third-party software, dependencies, media, fonts, and other assets retain their own licenses and terms. Users are responsible for checking those terms before use.
