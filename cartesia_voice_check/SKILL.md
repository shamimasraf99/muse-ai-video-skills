# Verify a Cartesia voice before batch synthesis

## Match the voice name to an ID

- Run the voices list operation from the Cartesia connector doc before you synthesize speech for a new voice.

- Read the `id`, `name`, `gender`, `language` and `description` fields from the list output and match the requested voice name to one entry.

- Do not copy a voice ID from memory, an earlier message or a label on a previous clip. Use only the ID from the current list output for the matched name.

- If no entry matches the requested name, show the closest candidates from the list and ask the user to choose instead of guessing an ID.

## Confirm with a short sample

- Synthesize one short sample line with the matched voice ID and save it as a separate file.

- Label the sample in your reply with the voice name and ID you actually used, and ask the user to confirm that voice before you generate more clips.

- Do not generate a full set of scene clips until the user confirms the sample voice.

## Generate the full set

- Use the confirmed voice ID for every clip in the set and keep the same model and language settings unless the user asks to change them.

- Name each output file with the voice name and the scene or clip number so the label on the file matches the voice that made it.

- Report the voice name and ID used for the finished set in the delivery message.

## Recover from a mismatch

- If the user says a voice sounds wrong, stop generating more clips with that ID.

- List the voices again, match the requested name to the current output, and synthesize a new short sample before you regenerate any full clip.

- Keep the mismatched clips apart from the finished set and do not deliver them as the requested voice.

## Available connectors

- [Cartesia](~/workspace/custom-connectors/custom.cartesia/CONNECTOR.md) for listing voices and synthesizing speech with its helper.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate short samples for two or three candidate voices from the live list when the user has not settled on one voice, and let the user pick before any batch run.
