# Low-Poly Shorts — Claude Code Skill

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Credit required](https://img.shields.io/badge/Credit-required-yellow.svg)](#licence--credit-required)

Make PS1-style low-poly shorts (YouTube Shorts, TikTok, Reels) with Claude Code — even if you have never touched 3D.

> **Using this skill? You must credit Nur Mohammad Duari.** See [Licence & credit required](#licence--credit-required).

The skill builds a small reusable Three.js engine once, then turns every new short into plain data: a script, a voiceover, word timestamps and a shot list.

> Created and maintained by **Nur Mohammad Duari**.
>
> With a cameo credit to **Joris der G**, whose original low-poly workflow inspired this skill — [thank you](ACKNOWLEDGEMENTS.md).

---

## What you get

- 9:16 vertical video, 1080×1920, 60 fps, 30–60 seconds.
- Authentic PS1 look: chunky low-poly models, vertex wobble, affine texture swim, fog, 5-bit colour with dithering, rendered at 540×960 and scaled up with nearest-neighbour.
- One recurring hero character that acts out every noun and verb in the script.
- A new camera angle roughly every 2 seconds, word-anchored cuts, small yellow captions.
- A reviewer loop that takes a short from ~30 mistakes down to 0.

## Repository layout

```text
lowpoly-shorts-skill/
├── README.md
├── LICENSE                    # CC BY 4.0 — credit required
├── CITATION.cff               # how to cite this skill
├── CODE_OF_CONDUCT.md         # Contributor Covenant 2.1
├── CONTRIBUTING.md            # how to help
├── SECURITY.md                # how to report a vulnerability
├── ACCESSIBILITY.md           # accessibility commitment and limits
├── ACKNOWLEDGEMENTS.md        # cameo credit to Joris der G
├── .github/
│   ├── ISSUE_TEMPLATE/        # bug, feature and accessibility forms
│   └── pull_request_template.md
└── lowpoly-shorts/            # copy this folder into ~/.claude/skills/
    ├── SKILL.md               # full step-by-step process
    └── references/
        ├── formula.md         # script formula measured on top low-poly channels
        ├── shots.md           # shot format, camera presets, timing
        ├── ps1-shader.md      # the PS1 look + starter shader
        ├── reviewer.md        # reviewer loop and contact sheets
        └── rules.md           # 30 mistakes from ~200 shorts
```

## Install (2 minutes)

1. Install [Claude Code](https://claude.com/claude-code).
2. Copy the folder `lowpoly-shorts` into your skills directory:
   - macOS / Linux: `~/.claude/skills/`
   - Windows: `%USERPROFILE%\.claude\skills\`

   ```bash
   git clone https://github.com/NurMohammadDuari/lowpoly-shorts-skill.git
   mkdir -p ~/.claude/skills
   cp -r lowpoly-shorts-skill/lowpoly-shorts ~/.claude/skills/
   ```

3. Open an empty folder in Claude Code and type:

   ```text
   /lowpoly-shorts build me the engine and a first 30 second test short about [your topic]
   ```

## What you need

- **Claude Code** (Pro or Max plan — the first engine build uses a good chunk of your weekly limit; every short after that is cheap)
- **Node 20+**, **Python 3.10+**, **ffmpeg** (Claude installs them with you)
- **A voice**: ElevenLabs or any text-to-speech
- **Free CC0 character**: Quaternius “Universal Animation Library”

## How it works

| Phase | What happens |
|---|---|
| 0 — Check the machine | Verify Node, ffmpeg, Python and a rendering browser. |
| 1 — Build the engine | HyperFrames project, Three.js renderer, PS1 shader, rigged hero, sets, auto-fit camera, word timing, captions, a 30 s pilot. |
| 2 — Make a short | Pick a format, write the script, record the voice, get word timestamps, build the shot list, rough cut, reviewer loop, sound, final render. |

Read `lowpoly-shorts/references/formula.md` before writing any script, and `rules.md` before every new short.

## References

| File | Contents |
|---|---|
| [`formula.md`](lowpoly-shorts/references/formula.md) | Script formula, numbers measured on top low-poly channels |
| [`shots.md`](lowpoly-shorts/references/shots.md) | Shot format, camera presets, timing |
| [`ps1-shader.md`](lowpoly-shorts/references/ps1-shader.md) | The PS1 look and a starter shader |
| [`reviewer.md`](lowpoly-shorts/references/reviewer.md) | Reviewer prompt and contact sheets |
| [`rules.md`](lowpoly-shorts/references/rules.md) | 30 mistakes that already happened, so you skip them |

## Licence & credit required

**© 2026 Nur Mohammad Duari — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).**

You may use, share, remix and even sell work made with this skill. The one condition: **you must give clear credit to Nur Mohammad Duari** wherever the skill or a project built from it is published, and link back to this repository.

Suggested credit (copy-paste):

> Built with the **Low-Poly Shorts Skill** by **Nur Mohammad Duari** — https://github.com/NurMohammadDuari/lowpoly-shorts-skill (CC BY 4.0)

For videos, put it in the description or pinned comment. For code or derivative skill packs, keep it in the README and source header. Removing the credit or presenting the skill as your own violates the licence.

If you modify the skill, say so and link the original.

## Credits

- Author and maintainer: **Nur Mohammad Duari** ([@NurMohammadDuari](https://github.com/NurMohammadDuari)).
- Original inspiration and cameo credit: **Joris der G** — thank you for the low-poly workflow this skill is built on. See [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md).
- Recommended character assets: [Quaternius](https://quaternius.com) (CC0), [Kenney](https://kenney.nl) (CC0), [Poly Pizza](https://poly.pizza) (CC0).
- Only use models and textures whose licence allows commercial use. Mark AI voice where the platform requires it.

## Community

- [Code of Conduct](CODE_OF_CONDUCT.md) — Contributor Covenant 2.1
- [Contributing](CONTRIBUTING.md) — how to propose a rule, fix a link or improve the workflow
- [Security policy](SECURITY.md) — report a vulnerability privately
- [Accessibility](ACCESSIBILITY.md) — supported environments, known limitations and how to report a barrier
- [Issues](https://github.com/NurMohammadDuari/lowpoly-shorts-skill/issues/new/choose) — bug, feature and accessibility templates
- [Cite this project](CITATION.cff)
