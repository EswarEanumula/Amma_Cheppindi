# Deep review checkpoint 001 — handdraw-story-video
2026-12-01. https://github.com/Anil-matcha/handdraw-story-video
Tree enumerated; 22 non-image/video blob entries listed. Eight files read in full (one_click.py in ranges 1–180 and 181–EOF); no execution. Blob hashes below pin observed content, not a single verified commit snapshot.
## Coverage
- scripts/make_lineart.py 4147fccfb5a626ab3d74b0c40e65bedba0f9957c
- scripts/build_story.py b348dcbff0a71ade53c14b3c60ccdc90f52f7549
- scripts/one_click.py 421b9c0011818462bcbef419519381fe0e8042f4
- tests/test_one_click_atlascloud.py e6549e34f75d257b71e692f52ed4b30cf21869f1
- docs/story-spec.md 286fc7485695240da624682d106d9e64a1c7a1c9
- SKILL.md 194009c7bbc5dc3b5b0c1932aada5294b20bfc25
- LICENSE 159b0a09ec54636b134ceaa5d2b32100560eb244
- requirements.txt e055a764324e2ddd6aaa79aadfde6b13a6513868
Remaining text files: .gitignore, README.md (earlier excerpt), agents/openai.yaml, two .gitkeep files, config.atlascloud.example.json, config.example.json, docs/image-generation.md, docs/prompts.md, docs/usage.md, examples/soy-milk-at-4am/README.md and story.json, templates/story-template.json and style-prompt.txt. Binary assets not inspected. Repository not yet fully reviewed.
## Pixel-aligned line art
Decode color image with OpenCV, compute grayscale G and HSV saturation S (0–255). Darkness D=clip((218-G)/185,0,1); neutrality N=1-clip((S-22)/92,0,1); ink=max(D*N^1.35,0.92*clip((72-G)/42,0,1)); clamp then exponent .72 and Gaussian blur sigma .28. Paper=clip(252+.06*(G-242),248,255). Output grayscale blend paper*(1-ink)+12*ink, uint8, same geometry. No dilation, so thin lines remain separated. This is a heuristic for dark neutral strokes, not semantic edge detection; dark saturated regions may become black masses. Generate one approved colored master, derive line layer locally; never generate separate mismatched drawings. Test on skin, hair, colored clothes, dark backgrounds and fine strokes; compare pixel alignment and contour readability. Prefer lossless PNG.
## Story and render
Eight causal beats: establish problem, affected reaction, prop clue, decision, visible help, continuation, another person's response, wide view of changed result. Each scene records event, people, place, prop, action/reaction, two details, framing. Source validates 7–9 scenes, 35–45s total, sum tolerance .01s, positive dimensions/fps/durations, unique IDs and image path strings, captions 0–3 lines, 18 Chinese characters/line, caption font 24–34, prop text 1–3 lines font 5–13. Adapt to Telugu grapheme-aware wrapping and measured rendered width, never truncate approved text. Check content hashes for duplicate assets, not only paths. Validate finite numbers, safe relative paths, unique safe identifiers, actual image dimensions and media decode.
Builder accumulates scene start times, emits SVG masks for line and color images with same origin/crop, scales mask X from 0 to 1; paused GSAP timeline registered for HyperFrames. Per 5s scene: fade in .04–.20s; captions enter .16s with .28s duration and .20s stagger; line wipe .55–1.80s; color wipe 2.15–4.30s; fade out near end; BGM fade .8s in and 1.2s out. Source has fixed 720x960 viewBox and fixed caption positions despite configurable output size; fixed animation offsets can exceed short scene durations. Adapt normalized timing to actual narration, 9:16 safe areas, no unnecessary flashes. HTML escaping is present but script interpolation and identifiers require stricter validation. Source defaults Chinese font; use Telugu shaping font and inspect actual render.
## Provider orchestration and risks
one_click.py generates eight scenes from configured chat API or generic fallback; normalizes IDs and fixed 5s duration; truncates captions by Python code points (unsafe for Telugu). Image adapter supports AtlasCloud asynchronous submit/poll and OpenAI-style synchronous image generation/edits. Reference images may be uploaded; defaults AtlasCloud polling 3s interval/300s deadline, request timeouts up to 300s. Output may be base64 or URL. Persist approved reference hashes, provider job ID and per-shot results; validate download origin, size, type and decode before promotion. No silent external upload or paid call. Important bug: --dry-run still calls generate_story before image guard, so configured text API can be called; --render can still invoke npx. Make true offline dry run enforce zero network and zero paid calls. Repeated runs overwrite same paths; add unique immutable run IDs, checkpointing and approved take protection. Reference upload repeats per scene; cache only with consent and provider lifetime policy. No automatic retries of paid submissions. Tests mock API defaults, env aliases, submit/poll/download and reference upload; fake bytes are not decoded; add failure, timeout, dry-run network prohibition, malformed response, cancellation, idempotency and real image fixture tests. Tests not run.
## License and dependency
MIT source license verified; numpy>=1.24, opencv-python>=4.8, requests>=2.31 are lower bounds, not locked. GSAP, HyperFrames, model weights, BGM and assets need independent license checks. Pin reviewed versions; no install or execution in this audit.
## Proposed acceptance gate
One approved illustration per scene, exact pixel alignment, no network during local render, approved Telugu narration and captions, scene timing fits speech, all masks and final frames checked, decode and audio verified. This is an additional illustrated format, not full character motion.

## Checkpoint 002 — remaining text coverage
Tree 13bd9dc3cf77c0144404d8db79d72a1e5075374e, nontruncated, 22 text blobs and three binary images. Remaining 14 text files read in full:
- .gitignore 5d60c6bd21598e039d770445725b08ab03b7440f
- README.md 396d98540ba21ef4f084dae1d1eff6dce9d3f329
- agents/openai.yaml 61944853842204430cd8f7d95065c20c3d54bbc9
- assets/audio/.gitkeep and assets/images/.gitkeep 8b137891791fe96927ad78e64b0aad7bded08bdc
- config.atlascloud.example.json 58f86c1ece43aa097122e2fbfe59026266827d65
- config.example.json bc4d39b578486934549859bf5122215cf6b381f2
- docs/image-generation.md fa1deb6d88118490225ea7d33c464b0a21b73870
- docs/prompts.md 302040ab9693e2f2a6df1eb3c1d1d30c505dc6e2
- docs/usage.md 20f504f33f989c3f70ad3073f0c06e102fea9d0d
- examples/soy-milk-at-4am/README.md 66d59ec96220d972d0271718707a1d57a43da17d
- examples/soy-milk-at-4am/story.json 80583505f12660e682b373266103b49209a49872
- templates/story-template.json 086dddc7e25be7f7afe8676972d805e76ece702c
- templates/style-prompt.txt 0d16201a2c7a40aefc6e216214c1a644873fc026
Binary exclusions: examples/soy-milk-at-4am/assets/images/scene-01-color.png, scene-01-line.png, examples/soy-milk-at-4am/preview.jpg. Not visually inspected. All enumerated text paths reviewed across two checkpoints, not verified as a single immutable snapshot. No tests run.
Additional lessons: stable style prefix plus scene variables (place/time, cast, action, prop, anchors, framing, visible emotional outcome), negative constraints against malformed anatomy, crowding and generated captions. Maintain separate approved character/style references, review each scene before dependent generation; previous scene alone can accumulate drift. Config separates image and story providers, environment key aliases, model-specific parameters, local asset paths. Language field exists but source uses hardcoded Chinese; do not assume localization support. README recommends Python 3.10+, Node18+, FFmpeg, GSAP3 and HyperFrames; pin versions after review. Example is incomplete (tree only one image pair despite documentation claiming three scenes); cannot use as runnable full fixture. Documentation says no overwrite but code writes existing paths; dry run text API issue remains. Ignore rules cover root assets and common media extensions but not all nested generated PNGs or runs; use explicit allowlisted commits, secret scanning and private asset directories. Preserve source attribution and independent asset rights.
