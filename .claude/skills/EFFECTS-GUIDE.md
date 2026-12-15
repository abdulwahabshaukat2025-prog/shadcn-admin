# Effects skill library

These skill packs come from GitHub. Each was read and checked before it was installed (MIT licence unless noted).

| Pack | Source | Skills | Good for |
|---|---|---|---|
| GSAP (official) | greensock/gsap-skills | gsap-core, -scrolltrigger, -timeline, -plugins, -react, -frameworks, -utils, -performance | Scroll animation, pinning, Flip, SplitText |
| Three.js | CloudAI-X/threejs-skills | threejs-fundamentals, -shaders, -geometry, -postprocessing, -interaction … (13) | 3D scenes, point clouds, custom shaders |
| Shaders | gokayfem/shader-skills | shader-art-coding | GLSL effects: distortion, noise, dithering |
| genjutsu | AThevon/genjutsu | cast, paint, bunshin (+ `_jutsu` modules) | Motion and wow-factor on a UI, art direction, whole sites |
| Awwwards | SandroHub013/awwwards-skill | awwwards | Premium "agency-grade" site standards |
| Remotion (official) | remotion-dev/skills | remotion-* (14) | Making videos with code: captions, effects, rendering. No licence file; Remotion needs a paid company licence for teams of 4+ |

## The 10 effects from the video, and which skill to use

| Effect | Skills |
|---|---|
| Exploded view | gsap-scrolltrigger, gsap-timeline |
| Before/after hero | gsap-plugins (Draggable), cast |
| Liquid distortion | threejs-shaders, shader-art-coding |
| Venom button | cast (canvas-generative module), gsap-core |
| Spiral gallery | threejs-fundamentals, threejs-geometry, gsap-scrolltrigger |
| Particle portrait | threejs-geometry (point clouds), threejs-shaders |
| Image accordion | cast (css-native module), gsap-plugins (Flip) |
| ASCII animation | cast (canvas-generative module), threejs-postprocessing |
| 3D parallax (depth map) | threejs-shaders, threejs-textures |
| Dither explosion | shader-art-coding, threejs-postprocessing, gsap-scrolltrigger |

## How these load

They live in this repo's `.claude/skills` folder, so they load automatically in any Claude Code session (web included) that opens this repo.

To install them somewhere else, run these in Claude Code:

```
/plugin marketplace add AThevon/genjutsu
/plugin install genjutsu
npx skills add greensock/gsap-skills -g
npx skills add CloudAI-X/threejs-skills -g
npx skills add gokayfem/shader-skills -g
npx skills add remotion-dev/skills -g
npx skills add SandroHub013/awwwards-skill -g
```

Or copy these folders into `~/.claude/skills/`.
