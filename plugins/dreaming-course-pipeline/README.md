# Dreaming Course for Claude

Start with `/dreaming-course-pipeline:dreaming-course` in Claude Code. Describe your students and the concept they find difficult. The plugin walks through seven choices, one question at a time, and reuses any details you already provided. You can also request an immediate draft and delegate particular choices.

```text
/dreaming-course-pipeline:dreaming-course Help me develop a teaching story. Ask what I want learners to understand and where I want the story to take place.
```

The skill asks about the learning purpose, the specific place, the shared metaphor, animal responses, future additions, the format and the story plan. The finished prose should show every agreed concept through an action and its consequence. If an agreed concept is missing, the skill revises the scene so a listener can infer it from what happens.

A story normally ends with a separate set of illustration prompts. Each scene has its own copyable text block, ready to paste into your preferred image tool. The default visual style is simple icons. You can request text only. Teaching notes, lecture material and slides are separate choices. The story ends on an action, consequence or image that leaves room for reflection.

## Install or update

Follow the [marketplace installation guide](../../README.md). For an existing CLI installation, run this command in your terminal and open a fresh Claude Code session.

```sh
claude plugin update dreaming-course-pipeline@dreaming-course-pipeline-marketplace
```

## Optional helpers

Use the main skill for story planning and revisions. The plugin also provides helpers for saving and organising files, reading source materials, checking local tools, planning lectures, revising illustration prompts and exporting PowerPoint. For example, use `/dreaming-course-pipeline:dreaming-course-build-pptx` when you want a deck from an agreed plan. The teaching conversation needs no Python or Office installation.

To request prompts directly for an existing story, select `dreaming-course-generate-images` and tell it which scenes to use. The existing skill name still works in installed copies after an update.

## Verification

The [dialogue scenarios](tests/dialogue-scenarios.md) cover planning, drafts and revision. Run the existing helper tests from the repository root with `python -m unittest discover -s tests`.
