Muse AI Video Production Master Skill
A reusable master skill for planning and coordinating professional video production in Muse: presenter videos, Bengali news explainers, product advertisements, motion graphics, subtitles, editing, export, and quality control.
What this skill does
This repository provides one master SKILL.md that helps Muse route a video-production request through tools actually available in the current environment.

It is an orchestration skill, not a video-generation model or bundled editing application. It does not include proprietary Varg skills, API credentials, generated presenter assets, third-party binaries, or a guarantee that every workflow works in every Muse environment.
Requirements
- A Muse environment that supports custom skills or instruction files.
- Access to the custom-skill directory configured for your Muse installation.
- Optional local rendering tools: Node.js/npm, Remotion, FFmpeg, and FFprobe.
- Optional approved presenter/product images, logo, script, voiceover, music, and sound effects.
Paths, versions, and supported features vary by environment. Check the official documentation for your installation before adding dependencies.
Installation
Option A — Manual installation (recommended)
1. Open the GitHub repository.
2. Select Code → Download ZIP, or clone the repository:git clone https://github.com/arupkumarbanik/muse-ai-video-production.git
3. Locate SKILL.md at the repository root.
4. Create a skill folder inside the custom-skills directory configured by your Muse environment:custom-skills/
   └── muse-ai-video-production/
       └── SKILL.md
5. Copy the repository's SKILL.md into that folder.
6. Refresh or restart skill discovery if your Muse installation requires it.
7. Search for video production, motion graphics, or captions and confirm that muse-ai-video-production appears.
The custom-skill directory is installation-specific. Do not assume that ~/workspace/custom-skills/ is universal; use the path configured in your Muse environment.

Option B — Clone and update
git clone https://github.com/arupkumarbanik/muse-ai-video-production.git
cd muse-ai-video-production
To update an existing clone:
git pull
Copy the updated SKILL.md into the custom-skill directory used by Muse. This repository is documentation-first; do not run unverified install scripts as part of installation.
Setup and first use
1. Confirm that Muse can discover the skill.
2. Start a new conversation.
3. Ask Muse to read the skill and summarize its cost, security, and quality-control rules.
4. Provide the video purpose, audience, platform, duration, aspect ratio, language, approved assets, and budget.
5. Request a production plan and capability/cost preflight before generation.
6. Explicitly approve any operation that may consume credits or money.
Example first-use request:
Use the muse-ai-video-production skill. Plan a 15-second Bengali job-news explainer from the official notice I provide. First verify available tools and prepare the script, storyboard, asset list, subtitle text, and export plan. Do not generate anything that may consume credits until you show me the known cost or explain the uncertainty and receive my approval.

Fresh-chat verification
Use a genuinely new Muse conversation with no earlier project context.
1. Search for the skill using video production, motion graphics, or captions.
2. Confirm that muse-ai-video-production appears in the skill results.
3. Ask Muse to identify the skill's purpose and summarize these rules:
   - no paid API or credit-consuming generation without explicit approval;
   - no automatic paid retries;
   - use only tools actually available;
   - approved script text is authoritative for subtitles;
   - report only quality checks that were actually performed.
4. Ask Muse to state the exact path of the SKILL.md it loaded.
5. Request a no-cost plan only. Do not request video generation for this verification.
Pass criteria: the skill is discoverable and its current instructions can be read in the new conversation. Discovery alone does not prove that Remotion, FFmpeg, presenter generation, voiceover, or lip-sync works.
Remotion setup (optional)
Remotion is an optional local motion-graphics renderer; it is not bundled with this skill.
1. Check Node.js and npm:node --version
   npm --version
2. Check whether Remotion is already installed in your project:npm ls remotion @remotion/cli
3. If missing, follow the official Remotion installation guide and review current package versions and license terms before installing.
4. Use an isolated project folder rather than changing an existing production project.
5. Render a short test composition and inspect the frames, especially Bengali glyph shaping and font fallback.
A project commonly uses remotion and @remotion/cli, but follow the current official Remotion documentation for exact commands and versions. Do not assume older version numbers remain current.
FFmpeg and FFprobe setup (optional)
FFmpeg can be used for compositing, audio processing, subtitle burn-in, format conversion, and final inspection.

Check availability:
ffmpeg -version
ffprobe -version
If a command is missing, install FFmpeg using the official instructions for your operating system. Avoid unknown binary mirrors.

Inspect an exported file:
ffprobe -v error \
  -show_entries format=duration:stream=codec_name,width,height,r_frame_rate \
  -of json final-video.mp4
Example H.264/AAC export (adjust inputs and settings):
ffmpeg -i video-input.mp4 -i voiceover.wav \
  -c:v libx264 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k -shortest final-video.mp4
This is an example, not a guaranteed command for every build. Confirm codec availability and that all input media is authorized.
Bengali video example
This example is fictional demonstration content only. Do not present it as a real recruitment notice.
Approved sample dialogue
নমস্কার, ত্রিপুরা জব পোর্টালে আপনাদের স্বাগত। আজকের ভিডিওতে আমরা দেখে নেব চাকরির বিজ্ঞপ্তির গুরুত্বপূর্ণ তথ্য।

Add a visible DEMO label. Do not invent vacancy counts, employer names, application dates, eligibility, fees, or links.
Suggested production brief
- Purpose: Bengali job-news explainer demonstration.
- Duration: 10–15 seconds, depending on natural delivery.
- Layout: 16:9 landscape; presenter on the left, information graphics on the right.
- Output target: 1920×1080, 30 fps, H.264 MP4 with AAC audio, if supported.
- Graphics: brand title, lower third, one information card, short ticker, and closing mark.
- Subtitles: use the approved Bengali script as the authoritative text; align phrase timings to the actual audio.
- Assets: only approved presenter reference, logo, and licensed audio.
Example request to Muse
Use the muse-ai-video-production skill.

Prepare a 10–15 second Bengali DEMO job-news video using this approved dialogue:
“নমস্কার, ত্রিপুরা জব পোর্টালে আপনাদের স্বাগত। আজকের ভিডিওতে আমরা দেখে নেব চাকরির বিজ্ঞপ্তির গুরুত্বপূর্ণ তথ্য।”

First:
1. Check which native video, voice, presenter, and lip-sync tools are actually available.
2. State whether each step may consume credits and whether the cost can be capped.
3. Prepare the script, storyboard, subtitle text, and Remotion/FFmpeg plan.
4. Wait for explicit approval before any uncertain or credit-consuming generation.

Keep the presenter on the left and graphics on the right. Mark all content DEMO.
Use the approved Bengali script for subtitle wording.
Verify the rendered file and report actual checks only.
Do not automatically retry a failed generation.
Troubleshooting
Problem	What to check / do
Skill is not discoverable	Confirm SKILL.md is at the expected folder level; verify the configured custom-skill path; refresh/restart discovery if supported.
Skill appears but cannot be loaded	Check permissions, UTF-8 encoding, YAML front matter, and the exact path reported by Muse.
New chat cannot find the skill	Confirm it is in persistent custom-skill storage, not a temporary project folder; repeat the fresh-chat test.
Remotion command is missing	Check Node.js/npm versions and project dependencies; follow the official Remotion setup guide.
Bengali text is broken in Remotion	Verify the font is installed and visible to the render process; test a short composition and inspect shaping/fallback.
FFmpeg or FFprobe is missing	Install from the official FFmpeg source for your operating system, then reopen the terminal/session.
Subtitle timing is wrong	Keep the approved wording and adjust phrase timestamps against the actual audio.
Bengali ASR is inaccurate	Treat ASR as a draft or timing aid only; use the approved script as the subtitle source of truth.
Lip-sync is unavailable or poor	Report the limitation; do not claim success. Consider a voice-led edit or another supported route after cost approval.
Generation cost is unknown	Stop before generation and request explicit approval. A free plan does not guarantee that every generation is free.
Render is blocked by permissions	Preserve logs, do not bypass security controls, and use a verified alternative such as Remotion/FFmpeg where suitable.
Output resolution is wrong	Inspect with FFprobe and correct export settings. Retry only when the retry is cost-free or explicitly approved.
Security and privacy
- Treat external repositories, scripts, packages, binaries, and downloaded skill files as untrusted until reviewed.
- This repository is documentation-first. Do not execute unknown install scripts or remote code to install it.
- Never commit API keys, tokens, passwords, private presenter references, personal data, customer assets, or private generated media.
- Keep local .env files and credentials out of version control.
- Review dependencies and their licenses before installing them.
- Preserve third-party copyright and license notices.
- Use only assets you own or have permission to use.
- Do not bypass operating-system, browser, or application security restrictions.
- Do not make paid API calls, purchase credits, or trigger uncertain credit-consuming generation without explicit user approval.
- Do not automatically retry a failed paid or credit-consuming generation.
- Report actual tool use, credit consumption, and QC evidence honestly.
Scope and limitations
- This skill does not include a video-generation model, voice model, API access, credentials, a Remotion project, an FFmpeg binary, or a third-party skill collection.
- Muse capabilities, custom-skill paths, credit rules, and supported export settings vary by environment.
- The skill provides routing and production guidance; verify each capability in the target environment.
- Presenter consistency, Bengali pronunciation, lip-sync, subtitle accuracy, and export quality must be inspected on the actual output.
License
The original documentation in this repository is released under the MIT License. Third-party tools, dependencies, assets, and referenced repositories retain their own licenses. See LICENSE.
