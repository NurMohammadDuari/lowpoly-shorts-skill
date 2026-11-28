# Contributing to Low-Poly Shorts

Thanks for wanting to improve the skill. Contributions of every size are
welcome — a fixed typo, a better camera preset, a new rule learned from a real
short, or a whole new reference page.

By participating you agree to our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug** with the bug report template.
- **Suggest a feature or a new rule** with the feature request template.
- **Improve the docs** — clearer wording, better examples, fixed links.
- **Share a result** — a short made with the skill, plus what broke and how you
  fixed it. Real failures become rules in `references/rules.md`.
- **Improve the shader or the camera formulas** in `references/`.

## Before you open a pull request

1. Search existing issues and pull requests so we do not duplicate work.
2. For anything larger than a typo, open an issue first and describe the change.
3. Keep one pull request focused on one topic.

## Repository layout

This repository is documentation and skill instructions, not an application.
There is no build step.

```text
lowpoly-shorts/SKILL.md          main workflow
lowpoly-shorts/references/       formula, shots, shader, reviewer, rules
```

## Style guide

- Write in plain, short sentences. The reader may have never used a terminal or
  3D software.
- Prefer concrete numbers ("1.5–2.5 s per shot", "540×960") over vague advice.
- Every rule should say what went wrong and what to do instead.
- Keep Markdown line length reasonable and use fenced code blocks with a
  language tag.
- Do not add tracking links, affiliate links or AI-generated filler.

## Commit messages

Use the imperative mood and a short subject line:

```text
Add craneDown camera preset
Fix broken Quaternius link
Clarify word-anchored shot timing
```

## Pull request checklist

- [ ] The change is described in the PR template.
- [ ] Links and file paths work.
- [ ] New rules are added to `references/rules.md` in the existing style.
- [ ] No secrets, tokens, personal data or copyrighted assets are included.
- [ ] You agree to license your contribution under CC BY 4.0.

## Licensing of contributions

This project is licensed under [CC BY 4.0](LICENSE). By submitting a
contribution you agree that it may be distributed under the same licence, with
credit to **Nur Mohammad Duari** as the project author.

## Credit

If you publish work made with this skill, credit the author as described in the
[README](README.md#licence--credit-required).
