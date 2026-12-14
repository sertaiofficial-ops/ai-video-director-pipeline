# Start here (no API, no code)

Use an AI chat assistant to prepare prompts. Choose the path that matches what you already have.

## I have a video or image whose visual language I like

1. Paste the [Graphic DNA skill](01-graphic-dna/skill/SKILL.md) into a new chat. Attach the reference and, if available, the character image you want to keep. If the assistant cannot inspect video, attach representative frames.
2. Describe a new scene in one sentence. Ask for a short style brief and one new poster prompt plus one matching image-to-video prompt. No example prompt pack is needed.
3. Check that the result names visible features from your reference, keeps your character distinct from the source, and stages a new scene. Save the style brief for reuse.

Try this request with your own reference: “Use this reference for light, colour and texture. Keep my character. Set a new shot at a closed train station and write one poster and one motion prompt.”

## I want to plan a clip for my song

1. Paste the [Song-to-Clip template](02-motion-poster/prompts/song_to_clip_prompt.md) into a chat. Start with the mood, a section description or a short creative brief. Lyrics and timing are optional.
2. If you have a Graphic DNA brief, paste it as the visual direction. It guides the look. The song brief guides the events and pacing. You can also describe the look yourself.
3. Ask for the number of scenes you need. Review the scene ideas and matched prompt pairs before producing media.

## I already have prompts or a starting frame

Use your preferred image/video generator manually. Generate the poster first, then give the poster and its matching motion prompt to the video generator. For local rendering or official Google Gemini/Vertex API tools, see [Motion Poster Production](02-motion-poster/README.md).

The [Signal demo](examples/signal-demo/) shows a reference-led result. [Echoes](examples/echoes-led-head/) shows an existing poster-to-video pair. The fixed 20+20 examples are for trying the [packaging tools](02-motion-poster/docs/production_reliability.md).
