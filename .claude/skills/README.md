# Claude Code skills

Project skills that Claude Code loads automatically when it works in this repo.

| Skill | What it does | Needs | Source |
|---|---|---|---|
| `claude-drawing` | Procedural illustration in 83 styles (ink wash, watercolour, ukiyo-e, stained glass, ...) with numpy + Pillow, no image model | Python 3, numpy, Pillow | [cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) (MIT) |
| `bang-motion` | Browser motion graphics (openers, bumpers, kinetic type, explainers) as a single `index.html`, optional MP4 export | Browser; Node + Chromium + ffmpeg for MP4 | [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) (MIT) |
| `vox-explainer` | Vox-style explainer videos from one topic prompt (script, voice-over, keyframes, animation, music, ffmpeg assembly) | `ATLASCLOUD_API_KEY` (paid, ~$3–8 per minute of video), ffmpeg, Python `requests` | [CK42BB/vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill) (MIT) |
| `hyperframes` | HyperFrames core skill: the render contract and work loop for turning HTML into video (launch films, explainers, charts, captions, overlays). Read first | Node 22+, FFmpeg, Chrome; CLI runs via `scripts/plugin-cli.mjs` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache-2.0) |
| `hyperframes-cli` | HyperFrames CLI by job: scaffold, lint/check, snapshot, timeline edits, preview, render, share | same as above | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache-2.0) |
| `hyperframes-registry` | ~450 ready-made HyperFrames blocks (transitions, titles, kinetic type, captions, charts, maps, 3D) installed as editable source | same as above | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache-2.0) |

Note: `claude-drawing/examples/` keeps the example **scripts** but not the rendered
sample images and GIFs (~156 MB) from upstream; see the source repo for those.

HyperFrames telemetry: the CLI sends anonymous usage counters by default (linked to a HeyGen
account once signed in). Set `HYPERFRAMES_NO_TELEMETRY=1` or run `hyperframes telemetry disable` to turn it off.
