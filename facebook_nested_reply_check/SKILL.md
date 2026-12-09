# Verify a nested Facebook reply

## Find the parent comment

- Read the post comments with `/opt/hatch/bin/facebook-cli post comments read` and keep the numeric comment ID of the comment you reply to.

- Read the writing comments guide in the Facebook connector doc before you add any comment or reply.

## Post the reply as a nested reply

- Run `/opt/hatch/bin/facebook-cli post comments add` with `--post-id`, `--text` and `--parent-comment-id` set to that parent comment ID.

- Never post a reply with only `--post-id`, because that creates a separate top-level comment instead of a nested reply.

- Keep the exact approved reply text in the command and include any signature line inside that same reply text.

## Verify the placement

- Read the `comment_url` in the receipt and check that it contains `reply_comment_id` before you report the reply as done.

- Report the reply as done only when the returned link confirms the nested placement.

- When the returned link does not contain `reply_comment_id`, treat the reply as a top-level comment and tell the user at once.

## Recover from a wrong top-level comment

- Stop and tell the user the reply went out as a top-level comment, with the comment ID and link from the receipt.

- Ask the user to delete the wrong top-level comment in the Facebook app, because the connector cannot delete personal comments.

- Post the correct nested reply only after the user approves the exact text again.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for reading post comments and posting nested replies with `/opt/hatch/bin/facebook-cli`.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Read the parent comment and the post link aloud in your draft message so the user can check the target before approval.
