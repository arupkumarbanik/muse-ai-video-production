# Muse AI Video Production Master Skill

A reusable master skill for planning and coordinating professional video production in Muse, including presenter videos, news explainers, product advertisements, motion graphics, subtitles, editing, export, and quality control.

## What this is

This package contains one master `SKILL.md` intended to route video-production requests through the tools actually available in a Muse environment.

It is an orchestration skill, not a video model or a bundled renderer. It does not include proprietary Varg skills, generated presenter images, API credentials, third-party binaries, or claims that every workflow has been tested.

## Install

1. Download or clone this repository.
2. Copy the `muse-ai-video-production` skill folder into the custom skills directory supported by your Muse environment.
3. Ensure the folder contains `SKILL.md` at its root.
4. Start a fresh conversation and search for `video production`, `motion graphics`, or `captions`.
5. Ask Muse to identify the skill and summarize its cost/authorization rules before attempting generation.

The exact skill directory varies by Muse setup. Use the custom-skill location documented by your installation. Do not run an unverified installer just to add this documentation.

## Example

> Create a 15-second Bengali news explainer from the supplied official notice. First prepare a factual script and storyboard. Check whether any native generation consumes credits and ask before using uncertain or paid generation. Use local motion graphics and FFmpeg if available, subtitle from the approved script, and report actual QC results.

## Safety

- No paid API or credit-consuming generation without explicit user approval.
- No automatic paid retries.
- No untrusted repository scripts.
- No invented factual claims, prices, or product details.
- No false `PASS` claims.

## License

MIT. See [LICENSE](LICENSE).

This license applies to the original files in this repository. Any third-party assets or dependencies retain their own licenses.
