# Image Generation Prompt Book

A practical, model-agnostic handbook for creating, editing, and iterating images with generative AI.

This repository is designed to be a **working prompt library**, not just a collection of one-line prompts. It explains how to structure prompts, control composition and visual style, preserve important details during edits, troubleshoot weak generations, and build reusable prompt assets.

## What this book covers

- A repeatable prompt-writing framework.
- Text-to-image prompting across illustration, photography, concept art, product imagery, environments, characters, diagrams, and marketing assets.
- Image editing and transformation workflows.
- Composition, camera, lighting, materials, color, and style control.
- Negative constraints and preservation instructions.
- Iteration, evaluation, and prompt debugging.
- Reusable templates and a growing example library.
- Research sources and further reading in [sources.md](sources.md).

## Repository structure

```text
.
├── README.md
├── lessons.md
├── sources.md
├── 00-foundations/
│   ├── prompt-anatomy.md
│   ├── workflow-and-iteration.md
│   └── quality-checklist.md
├── 01-prompt-patterns/
│   ├── text-to-image.md
│   ├── image-editing.md
│   ├── image-to-image.md
│   └── consistency-and-reference-images.md
├── 02-visual-domains/
│   ├── photography.md
│   ├── illustration-and-anime.md
│   ├── fantasy-and-concept-art.md
│   ├── product-and-commerce.md
│   ├── marketing-and-social.md
│   └── diagrams-and-educational-visuals.md
├── 03-techniques/
│   ├── composition-and-camera.md
│   ├── lighting-and-color.md
│   ├── materials-and-textures.md
│   ├── typography-and-layout.md
│   └── negative-constraints.md
├── 04-prompt-library/
│   ├── character-prompts.md
│   ├── environment-prompts.md
│   ├── animal-prompts.md
│   ├── object-and-product-prompts.md
│   └── scene-and-story-prompts.md
└── templates/
    ├── text-to-image-template.md
    ├── image-edit-template.md
    └── prompt-review-template.md
```

## How to use the book

1. Start with [Prompt Anatomy](00-foundations/prompt-anatomy.md) to understand the components of a strong prompt.
2. Choose a workflow in [Prompt Patterns](01-prompt-patterns/).
3. Pick a visual domain and borrow a relevant example.
4. Adapt a template instead of copying it blindly.
5. Generate, inspect, and revise one meaningful variable at a time.
6. Record reusable discoveries and failures in [lessons.md](lessons.md).

## Core principle

Describe the image you want the model to construct. Be explicit about the subject, visible attributes, action, setting, composition, lighting, visual treatment, and constraints. Avoid piling on contradictory adjectives or relying on vague quality words to do the work.

A prompt is a specification for a visual result. It should make the important decisions clear while leaving the model room to render the image naturally.

## Model compatibility

The examples are written to be broadly portable. Different image models interpret language, reference images, aspect ratios, inpainting masks, and negative prompts differently. Treat model-specific syntax as an optional adaptation, not a universal rule. Always verify the controls supported by the tool being used.

## Contribution rules

- Keep prompts self-contained and copyable.
- Explain what each prompt is intended to achieve.
- Separate required details from optional variations.
- State what must remain unchanged when editing an existing image.
- Never claim a prompt guarantees exact text, identity, anatomy, or layout across every model.
- When a prompt is based on a real reference image, describe the reference accurately and do not invent unseen details.
- Add durable lessons to `lessons.md` when a repeated failure or useful technique is discovered.
