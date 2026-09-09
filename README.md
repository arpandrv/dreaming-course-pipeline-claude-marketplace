# Dreaming Course Pipeline — Claude Code Marketplace

This repository is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) containing the **Dreaming Course Pipeline** plugin: lecturer-led, story-based lecture design through a conversation about threshold concepts, misconceptions and learning goals, with optional reference files, illustrations and PowerPoint output.

The plugin itself lives in [`plugins/dreaming-course-pipeline`](./plugins/dreaming-course-pipeline) — see that folder's [README](./plugins/dreaming-course-pipeline/README.md) for what it does.

## Add this marketplace in Claude

1. Go to `claude.ai/customize/plugin`.
2. Click **Add** → **Add marketplace** → **Add from repository**.
3. Enter this repository (`arpandrv/dreaming-course-pipeline-claude-marketplace`, or its full URL).
4. Install the **Dreaming Course Pipeline** plugin from the marketplace list.

## Add this marketplace in the Claude Code CLI

```sh
/plugin marketplace add arpandrv/dreaming-course-pipeline-claude-marketplace
/plugin install dreaming-course-pipeline@dreaming-course-pipeline-marketplace
```

## Repository layout

```
.claude-plugin/marketplace.json          # marketplace manifest (this repo)
plugins/dreaming-course-pipeline/
  .claude-plugin/plugin.json             # plugin manifest
  skills/                                # SKILL.md files Claude loads
  references/                            # supporting reference material
  scripts/                               # helper scripts used by the skills
  README.md                              # plugin-specific documentation
```

This layout mirrors the [Codex plugin marketplace](https://github.com/arpandrv/dreaming-course-pipeline-marketplace) that the same plugin content was adapted from — only the marketplace/plugin manifest structure changed to match Claude Code's format; the skills, scripts and reference content are unchanged.
