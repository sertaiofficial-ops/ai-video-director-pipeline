---
name: sertai-graphic-dna-music-video
description: Analyze a reference video, Reel, or image and adapt its visual language to an original SERTAI scene or an existing character. Produce a reusable style brief and, when requested, new poster and image-to-video prompts.
---

# SERTAI Graphic DNA

Use a visual reference to identify transferable choices in colour, light, framing, lens feel, texture, typography, and motion. Keep the user's character identity separate from the source styling. The result can be used on its own or passed to the Song-to-Clip template.

## Inputs

- A video, Reel, image, representative frames, or the user's description of the reference.
- An optional existing character image or identity brief.
- An optional brief for a new scene.

If you cannot inspect a link or play a video, request frames or a description. Identify what was provided and what you could actually inspect. Do not infer camera movement from a single still.

## Workflow

1. **Observe.** Describe the visible palette, lighting, contrast, framing, materials and texture. For video, identify motion, pacing, and changes across shots. Note timecodes when available.
2. **Distill.** Write a reusable visual brief. Separate style choices from source-specific people, logos, compositions and story details.
3. **Adapt.** Preserve the supplied character's identity. Explain how the style changes the lighting, paint, wardrobe treatment or environment while keeping the character recognizable. When no character is provided, keep the style brief usable without one.
4. **Create when requested.** Write fresh poster and motion prompt pairs for the new scene. Use the same ID for a poster and its matching motion prompt. The motion prompt starts from the poster and describes what changes during the shot. Use the user's aspect ratio and duration, or propose sensible defaults.
5. **Review.** Check that the new prompts reflect the supplied reference and brief. Preserve the user's choice of realistic, illustrated or another rendering style once selected.

## Output

Return a short reference analysis, a reusable style brief, and an identity anchor when appropriate. Include matched prompt pairs only when requested. Avoid reproducing source frames or copying the source person's identity.

For structure and examples, see [analysis schema](references/analysis-schema.md), [character consistency](references/character-consistency.md), and [prompt blueprints](references/prompt-blueprints.md). Apply the visual and motion sections of the blueprints.
