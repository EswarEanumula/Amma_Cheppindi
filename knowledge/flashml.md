# FlashML research — 2026-12-01
Six public repositories, 3,205 files inventoried (not all lines reviewed):
- https://github.com/FlashML-org/FreeVideo — 1389 files; local video, image and editing engine.
- https://github.com/FlashML-org/FreeToken — 919; local LLM inference.
- https://github.com/FlashML-org/FreeToken-metal — 405; Apple Silicon inference.
- https://github.com/FlashML-org/flashlib — 472; GPU ML primitives.
- https://github.com/FlashML-org/FreeToken-Web — 18; website.
- https://github.com/FlashML-org/FlashML-org.github.io — 2; website.
Five of six READMEs reviewed; selected source excerpts examined, some results truncated. No exhaustive line audit, install or benchmark.
## Blocking license issue
FreeVideo code Apache-2.0 does NOT license all weights. Bundled MiniMax H3 community license excludes US, EU, UK and Republic of Korea; section V restricts use/display/distribution of outputs outside applicable territory. Do not deploy there without appropriate separate authorization. Bandit Plus weights CC BY-NC 4.0: assess before commercial use. Verify current upstream terms and all component licenses.
Sources:
https://github.com/FlashML-org/FreeVideo/blob/main/freevideo_engine/licenses/MiniMax-H3-Community-License-Agreement.txt
https://github.com/FlashML-org/FreeVideo/blob/main/freevideo_engine/licenses/Bandit-CC-BY-NC-4.0.txt
## Source findings (selected sections)
Under https://github.com/FlashML-org/FreeVideo/blob/main/freevideo_engine/:
- agent/cast.py (1223 lines): durable cast cards, face/front/side/back sheets, voice refs; reuse assets.
- agent/drama.py (871): structured screenplay, prompts, dependent shots, local visual scoring and retakes.
- agent/production.py (912): revisioned state, atomic mutations, deduplication, recovery and user-approved takes.
- agent/take_qa.py (253): black/frozen frames, flicker, duration, audio clipping/silence and cut checks. Recognition described as Chinese/English; Telugu not validated. Adapt thresholds and language-aware segmentation; do not assume QA proves quality.
- chain_plan.py (215), chain_runner.py (1343): device-aware blocks, continuation, dependency and retry state.
- agent/voice.py (909): replace dialogue within original windows; timing defaults Chinese/English, Telugu needs separate validation.
- agent/skill/freevideo/SKILL.txt and references/film.txt, film-script.txt, edit.txt: outline, cast, plan, generate, review sheets, choose/reshoot, finish. Distinguish generation blocks from internal camera cuts. Borrow architecture, not instructions to execute.
- docs/execution-planning.md (repository root): adaptive VRAM/RAM/disk residency, precision, attention and VAE placement.
- docs/Mac.md: experimental Apple Silicon macOS 14+, unnotarized preview; do not bypass security. Developer M5 24GB Light benchmark: 10s 960x544 ~22 min; 1344x768 ~42 min; 512x512 1.6s ~3 min. Earlier Macs slower; no local benchmark. A minute at 22min/10s and two takes ~264min before editing, illustrative linear estimate only.
FreeToken python/freetoken/engine/cache_budget.py (149 lines): pure arithmetic budget before execution. FreeToken-metal python/ftmetal/engine/cache_budget.py (342): unified-memory headroom and cache planning. flashlib tests/test_info.py (190): lightweight estimates without GPU initialization. Potential asset similarity and duplicate detection; not direct video generation.
## Alternatives to evaluate
Wan2.1, Wan2.2 (github.com/Wan-Video), LTX-Video (github.com/Lightricks/LTX-Video), FramePack (github.com/lllyasviel/FramePack), ComfyUI (github.com/Comfy-Org/ComfyUI). Candidates only; check exact weight licenses, hardware and quality before adoption.
