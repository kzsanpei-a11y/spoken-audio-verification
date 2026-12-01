# Spoken Audio Verification

## Check the finished render by transcription

- Use [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) to transcribe the finished audio file and compare the transcript with the script sentence by sentence before you deliver it.

- Treat a volume check, a pause check, a duration check, and listening to only part of the file as insufficient on their own, because they do not catch a repeated phrase or invented words.

- Do not call a render checked until the transcript matches the script with no repeated phrase, no invented words, no missing sentence, and no change in order.

- If the transcript shows a defect, fix the script or the render and transcribe the new render again from the start.

## Build long audio in verified chunks

- Synthesize long audio in short chunks instead of one long render.

- Transcribe each chunk and compare it with its part of the script before you join the chunks.

- Join only chunks that passed, then transcribe the joined file and compare it with the full script again before delivery.

- Keep each sentence short with one idea in it.

- Avoid long noun phrase chains that repeat the same ending, because they blur together when heard.

- Re-render a chunk when its pacing is off, because pacing varies between renders of similar text.

## Separate the maker from the checker

- Have a different agent run the final transcription check from the agent that made the audio.

- Do not use your own check as the final check.

- Deliver only a file that the separate checker passed.

- If the checker finds a defect, fix it and send the new render back to the separate checker.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a transcript with the audio when the listener may need to check exact details.

- Ask whether the listener wants a shorter version when a render keeps failing at the same passage.

- Rewrite a passage that keeps failing instead of re-rendering the same words again.
