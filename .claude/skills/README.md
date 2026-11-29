# Claude Code skills

Project skills that Claude Code loads automatically when it works in this repo.

| Skill | What it does | Needs | Source (MIT) |
|---|---|---|---|
| `claude-drawing` | Procedural illustration in 83 styles (ink wash, watercolour, ukiyo-e, stained glass, ...) with numpy + Pillow, no image model | Python 3, numpy, Pillow | [cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) |
| `bang-motion` | Browser motion graphics (openers, bumpers, kinetic type, explainers) as a single `index.html`, optional MP4 export | Browser; Node + Chromium + ffmpeg for MP4 | [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) |
| `vox-explainer` | Vox-style explainer videos from one topic prompt (script, voice-over, keyframes, animation, music, ffmpeg assembly) | `ATLASCLOUD_API_KEY` (paid, ~$3–8 per minute of video), ffmpeg, Python `requests` | [CK42BB/vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill) |

Note: `claude-drawing/examples/` keeps the example **scripts** but not the rendered
sample images and GIFs (~156 MB) from upstream; see the source repo for those.
