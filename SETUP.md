# Setting up AGLASIS

This guide walks maintainers through setup and the first supervised run. It assumes you maintain a Discord server and a GitHub repository and use an agent that supports skills. [SKILL.md](SKILL.md#prerequisites) defines the agent's requirements and procedure.

You need about half an hour, most of it in the Discord developer portal. Steps 1 and 2 are yours alone — they involve creating a bot and holding its token. Everything after that, an agent can help with.

## 1. Create the Discord bot

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and create a new application. Its name and icon are what server members will see on AGLASIS's replies, so pick something that reads as the project's feedback carrier.
2. In the **Bot** section, add a bot and copy its **token**. Store the token in your agent environment's secure credential storage. Never put it in the config file, in a repository, or in chat.
3. Under **Bot → Privileged Gateway Intents**, enable **Message Content Intent** so AGLASIS can read other users' posts over REST. Leave the other privileged intents off.
4. In **OAuth2 → URL Generator**, choose the `bot` scope and these permissions only:
   - View Channel
   - Read Message History
   - Send Messages
   - Send Messages in Threads
5. Open the generated URL and invite the bot to your server.

After inviting the bot, check its effective permissions in each configured channel. For forum replies, check **Send Messages in Threads** on the parent forum channel. Restrict access to the selected channels and leave all moderation and administrator permissions off.

## 2. Prepare the channels

1. Decide which channels carry feedback worth filing — typically one requests channel per language. AGLASIS reads only the channels named in the config. Both text channels and forum channels work; request channels are usually forums, where each post is a thread, and AGLASIS reads them that way.
2. Add a line to each channel's topic telling posters what happens to their words, for example: "Opinions posted here may be summarised and published as GitHub Issues (without your name)." Posters deserve to know before their words travel.
3. Turn on Developer Mode in your Discord client (Settings → Advanced) and copy the server ID and the channel IDs (right-click → Copy ID). You will put them in the config.

## 3. Prepare GitHub access

AGLASIS needs to search Issues and create Issues in the target repository. The simplest setup is the `gh` CLI signed in as a maintainer. If you use a token instead, a fine-grained token with Issues read/write on that one repository is enough. Keep it in secure storage like the bot token.

If the repository uses labels, create the origin label from the config (the sample uses `from-discord`) before the first run, so filed Issues are easy to filter.

## 4. Write your config

Copy `config.template.yaml`, fill in your values, and save the copy with your project's files under a name you will remember, for example `aglasis-config.yaml`. `config.sample-astarot.yaml` is a complete worked example.

Keep the config and the state file out of any public repository if they would reveal anything you do not publish anyway; channel IDs of public channels are fine to share, state files are not (they are working data).

## 5. Trial read (no filing)

Ask your agent to run the skill with your config in **trial mode**: read the new posts, sort them, check duplicates, clean the text, and show you the drafts — but file nothing and send no replies. Read the drafts as a poster would: is the meaning intact, is anyone identifiable, did anything secret slip through? Adjust the config's messages and labels based on what you see.

The trial also creates the state file with the current watermarks, so the first real run starts from "now" instead of the whole channel history. If you want history covered, say so before the trial; the agent can set the starting watermark back deliberately.

## 6. First real run and the daily schedule

Approve a small first batch yourself and watch the filed Issues and the replies land. When the shape looks right, put the run on a schedule in your agent environment (once a day is the recommended default) with the instruction to present drafts for approval each run. Approval stays per-batch: the schedule automates the reading and drafting, never the filing.

## If something goes wrong

- **The bot cannot read a channel.** Check View Channel and Read Message History, including channel overrides. AGLASIS skips unreadable channels and reports them so you can fix access before the next run.
- **Posts appear empty.** If other users' posts are missing text, embeds or attachments, check Message Content Intent in step 3 of [Create the Discord bot](#1-create-the-discord-bot).
- **Issues are filed but replies fail.** Check Send Messages for a text channel or Send Messages in Threads on the parent forum channel. Use the run report to identify missing replies. Send them manually or fix the permission and ask the agent to retry only those replies without filing the Issues again.
- **A secret was posted**: AGLASIS never carries it into an Issue; it warns the poster instead. If the secret is real, tell the poster to revoke it — removing the post does not un-leak a key.
