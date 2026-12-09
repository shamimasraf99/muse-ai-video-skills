# Additions to already published social posts

## Check whether the post or comment is already published

- Check the publication state before you act on any addition, correction, signature line or follow-up wording for a post, comment or reply.

- Treat wording such as follow-up, add this or also include this as ambiguous when the original is already published, and do not treat it as an instruction to publish a second post, comment or reply.

- When you are unsure whether the original went out, read it back through the connector before you publish anything else, and do not publish a second copy while the first result is uncertain.

## Edit a published post or handle a published comment addition

- When the original is a published post on the user's profile or in a Group, edit that post instead of sending a separate post. Combine the addition with the original wording into the complete replacement text and get fresh approval of that full text before you edit.

- Run `/opt/hatch/bin/facebook-cli post edit --post-id '<returned post ID>' --message '<complete replacement text>'` for a profile or Group post edit. Read the editing posts guide before you edit.

- For a published post on a Page the user manages, follow the Page publishing guide and edit that published post instead of creating a separate Page post.

- When the original is a published comment or reply, stop before any new publish command and tell the user the addition cannot be added by editing the published comment or reply through the connector.

- Give the manual edit or delete steps for that network and ask how the user wants to proceed, instead of sending the addition as a separate post, comment or reply.

## Fold an unpublished addition into the draft

- When the original is still a draft or scheduled, fold the addition into that exact draft and show the full revised text and media to the user.

- Publish or schedule the revised version only after fresh approval of that revised version.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for personal posts, comments and replies, and for Page drafts, posts and scheduling, plus its limits on reactions, edits and deletions.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm whether an addition belongs inside the original item or as a new item whenever the publication state or their wording is unclear.
