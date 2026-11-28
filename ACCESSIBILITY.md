# Accessibility

## Our commitment

Low-Poly Shorts is a documentation project that helps people make video. We
want the instructions, the repository and the videos the skill produces to be
usable by as many people as possible. Accessibility reports are treated as
bugs, not nice-to-haves.

## Supported environments

| Area | Supported |
|---|---|
| Operating systems | macOS, Linux, Windows (WSL or native) |
| Shells | bash, zsh, PowerShell |
| Browsers for the docs | Current Chrome, Firefox, Safari and Edge |
| Screen readers | NVDA, JAWS, VoiceOver, Orca (best effort) |
| Claude Code | Current release, terminal and desktop |
| Video output | 9:16, 1080×1920, 60 fps, H.264 MP4 |

## Accessibility measures in this project

- Plain-language instructions, short sentences, one action per step.
- Every image or diagram has a text description; decorative images are marked.
- Headings follow a logical order so screen-reader navigation works.
- Code blocks are labelled with their language and are copy-paste ready.
- Colour is never the only way information is conveyed.
- The generated videos use on-screen captions, and the workflow keeps captions
  short and high-contrast (yellow on a dark scene) as described in `SKILL.md`.

## Known limitations

- **Video is a visual medium.** Shorts made with this skill are not
  audio-described by default. Creators should add a description track or a
  narrated version if their audience needs one.
- **Captions are burned in.** The skill writes captions from the transcript, but
  they are short phrases, not full SDH captions. No sound-effect captions are
  generated.
- **The PS1 look is intentionally low-contrast and dithered.** Fast cuts,
  flicker and camera shake can affect photosensitive viewers. The rules advise
  short fast moves followed by a hold, but creators must add their own
  photosensitivity warning when needed.
- **The reviewer loop is visual.** It checks frames, not screen-reader output.
- **Terminal steps assume a keyboard.** Some setup steps have no GUI
  alternative.

## Reporting an accessibility barrier

If something in this repository or in the workflow blocks you, please open an
issue using the **Accessibility** template:

<https://github.com/NurMohammadDuari/lowpoly-shorts-skill/issues/new/choose>

Describe:

- what you were trying to do,
- the assistive technology and version you use,
- the step or file where it failed,
- what would have worked better.

We aim to acknowledge accessibility reports within **7 days**. If the report
contains private information, use the private channel in
[SECURITY.md](SECURITY.md) instead.
