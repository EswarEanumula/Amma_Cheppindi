# Implementation roadmap (proposed, not implemented)
1. Baseline existing production pipeline. Create one original Telugu 20–30s moral story with deterministic animation, approved narration and reusable cast.
2. Add structured episode artifacts: episode.yaml (audience, lesson, language, copy, rights); character-bible/; shots.json (stable IDs, camera/action, dependencies, seeds, review); VIDEO.md (overview and per-shot notes); timeline.json (canonical audio/video/captions); qa-report.json (technical checks, human approvals).
3. Add preview/contact sheets, automated FFmpeg decode and defect checks, Telugu proofreading and human quality gate. Preserve approved takes, retry only failures, persist job state.
4. Evaluate local LLMs including FreeToken-metal against Telugu rubric, compare with simpler local engines. Check hardware and license before installing. Use isolated environment and no external uploads.
5. Evaluate HyperFrames and local video model candidates with a fixed benchmark: identity, motion, language, duration, memory, runtime, disk, rights and cost. No MiniMax H3 deployment in excluded territories absent authorization.
6. Hybrid production: deterministic reusable animation for most scenes; licensed generative video for complex shots; separate narration and captions; multilingual reuse.
7. Maintain experiment log: version, hypothesis, single change, fixed inputs, output metrics, human feedback, time/cost, keep/revert. Prioritize child comprehension and quality over engagement.
No runtime code, CI, n8n, model weights or third-party scripts changed by this knowledge-base commit.
