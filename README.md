# Web Launch Check Skills

A portable Agent Skill for checking whether a website or browser-based app is ready to launch. Use it to explain a launch term, diagnose one issue, or review a release. It separates confirmed blockers from gaps in evidence so you know what to fix or verify next.

The skill covers 51 checks across 11 areas, including security, privacy, deployment, accessibility, performance, and discoverability. It loads only the references relevant to the request. A review starts with read-only evidence; it does not authorize changes or testing outside the approved scope.

## Use

- **Get ready to launch:** “Review this staging site for launch. List confirmed blockers and what still needs proof. Don’t change anything.”
- **Investigate one issue:** “Why isn’t the social preview showing the right image? Check only page metadata.”
- **Understand a term:** “What’s the difference between a canonical URL and a redirect?”

Each check gives you a plain definition, copy-ready wording to give an agent, the closest thing not to confuse it with, and the evidence needed to pass. The domain pages separate the original checklist from the added checks.

For example, the [social preview check](web-launch-check/references/seo-meta.md#social-share-preview-image-open-graph) separates two questions: **Does the page deliver the right image URL?** and **Has the sharing platform actually shown that image?** If you only have a saved HTML file, report what its metadata says and leave the live preview unverified.

Start with [the skill](web-launch-check/SKILL.md) or browse the [check index](web-launch-check/references/check-index.md).

## Install

Clone this repository or choose **Code → Download ZIP**. Copy the `web-launch-check` folder into a skills directory your agent recognizes. Keep `SKILL.md` and `references/` together. Discovery and invocation vary by harness; follow its Agent Skills instructions.

In Codex, put the folder under `.agents/skills/` in one project, or under `~/.agents/skills/` for all projects (Windows: `%USERPROFILE%\.agents\skills\`). Then invoke `$web-launch-check`. See [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

## Attribution

This skill adapts [Shenyuan Wang’s original 20-item web launch checklist](https://x.com/ShenyuanNext/status/2130310114129371542) and adds 31 checks. The [source map](web-launch-check/references/sources.md) identifies which checks came from the original list. This adaptation is not affiliated with or endorsed by the author.

Companion repos: [Design Vocabulary Skills](https://github.com/masterjaso/design-vocab-skills) and [Game Vocabulary Skills](https://github.com/masterjaso/game-vocab-skills).

## Licensing

This repository does not include an open-source license. The cited post remains the work of its author.
