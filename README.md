# @outofmilkbot Agent Skill

![type](https://img.shields.io/badge/type-Agent_Skill-blueviolet)
![works with](https://img.shields.io/badge/works_with-Claude_Code-D97757?logo=claude&logoColor=white)
[![license](https://img.shields.io/github/license/outofmilkbot/outofmilkbot-agent-skill)](LICENSE)

An [Agent Skill](https://agentskills.io) that lets Claude Code, or any agent that reads `SKILL.md`, set your reminders in [@outofmilkbot](https://t.me/outofmilkbot), the Telegram reminder bot that reads plain sentences in English and Persian.

Tell your agent "remind me to check the deploy at 6" or "what reminders do I have this week", and the reminder shows up in Telegram with snooze buttons. The agent sends your own words, so the bot reads them with your time zone and settings, the same as a message you'd send it.

In Claude Code you can also call it by name: `/reminder call mom tomorrow at 5pm`, or `/reminder` alone to list what's coming up.

Ask for a random time ("remind me to stretch at a random time tomorrow", "3 random times a day") and the bot picks one without telling you or the agent: both only see the range.

## Install

```bash
npx skills add outofmilkbot/outofmilkbot-agent-skill
```

### Manual

```bash
git clone https://github.com/outofmilkbot/outofmilkbot-agent-skill.git ~/.local/share/outofmilkbot-agent-skill
mkdir -p ~/.claude/skills && ln -s ~/.local/share/outofmilkbot-agent-skill/skills/reminder ~/.claude/skills/reminder
```

`git -C ~/.local/share/outofmilkbot-agent-skill pull` updates it.

Install it either of these ways rather than as a Claude Code plugin: a plugin puts its own name in front of the command, so you'd type `/outofmilkbot:reminder` instead of `/reminder`.

## Connect your chat

No URL or key lives in this repo. Each chat with the bot has its own private URL, which the skill reads from a file:

1. Send `/api` to [@outofmilkbot](https://t.me/outofmilkbot) and tap **Create URL**.
2. Run the line the bot shows. It saves the URL to `~/.config/outofmilkbot/url`, readable only by you:

```bash
mkdir -p ~/.config/outofmilkbot && (umask 077 && echo 'https://.../h/<token>' > ~/.config/outofmilkbot/url)
```

The bot deletes that message after 10 minutes and can't show the URL again. Lost it? Send `/api` and tap **New URL**, which also turns the old one off.

For a group, an admin sends `/api` in the group, continues in private chat, and runs the line shown there. It saves the group's URL to `~/.config/outofmilkbot/groups/<name>`, and the agent uses it when you mention that group.

## Good to know

- Anyone with a chat's URL can read and change its reminders. Treat it like a password: **Revoke** in `/api` turns it off, and the `/api` screen shows when it was last used.
- Reminders made this way are marked 🤖 in Telegram, come with a silent confirmation, and count toward the chat's 300 reminders a day.
- When a time could be read two ways (`at 7`, `next Friday`, `3pm IST`), the bot picks the same reading it would in chat, and the agent tells you the other one.
- The bot runs on Cloudflare `workers.dev`, which is filtered in Iran: the agent's requests need unfiltered internet, even when Telegram works.

## What's in here

- `skills/reminder/SKILL.md`: the skill, with the whole API (create, list, change, snooze, delete, errors).
- `.claude-plugin/`: plugin and marketplace manifests, kept for installs made that way.

## License

MIT. See [LICENSE](LICENSE).
