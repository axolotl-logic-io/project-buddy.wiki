# Project Buddies site

This wiki documents the Project Buddies Blender tutor site, its design decisions and its operating practices. GitHub issues track remaining work; the repo's `README.md` covers setup and commands, and `AGENTS.md` holds the coding, test and production rules.

## Product and practices

- [Blender AI tutor](Blender-AI-Tutor): product scope, version 1 acceptance criteria and validation gaps.
- [Decisions](Decisions): design choices and rejected alternatives, grouped by area. Issues and code comments refer to decisions by slug, such as `claude-spend-quota`.
- [Coding practices digest](Coding-Practices-Digest): a summary of the repo's rules. These apply to every app and tool, not only the site.
- [Site operations](Site-Operations): operational notes and troubleshooting observations that supplement the README.

## Issue pipeline

- [Issue pipeline in ecosystem](https://github.com/axolotl-logic-io/ecosystem/wiki/Home).

## Historical reference

- [How the build runs](How-the-Build-Runs): the retired staged-build process, before the issue pipeline.
- [Retrospectives](Retrospectives): lessons from completed build stages, not current operating instructions.

## Edit the wiki

Follow the [wiki style guide](style-guide). The wiki is a Git submodule at `wiki/`, not an ignored folder. In an existing code checkout, initialize the pinned revision with:

```bash
git submodule update --init --recursive
```

Run this again after switching branches or pulling to read the revision pinned by the code. Wiki edits belong to the wiki repository; recording a new pin in the parent repository is a separate change.

For pipeline provisioning and wiki handling, see the [ecosystem wiki](https://github.com/axolotl-logic-io/ecosystem/wiki/Home).
