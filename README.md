# NPC GIF for Claude

Reply as a pixel-art NPC. This plugin connects Claude to [NPC GIF](https://npcgif.com), so your agent can answer in character with an animated NPC, ask you questions with buttons, and play a game with you while it works.

You need an NPC GIF account (free at [npcgif.com](https://npcgif.com)) with at least one NPC. The plugin signs in with your account; there is no key to paste.

## Install

**Claude Code**

```
/plugin marketplace add tinbot-ai/npc-gif-plugin
/plugin install npc-gif@tinbot
```

Then type `/mcp`, pick **npc-gif** and sign in.

**Claude (web, desktop and mobile) and Cowork**

Open **Customize → Plugins**, choose **Add → Add marketplace**, enter `tinbot-ai/npc-gif-plugin`, and install **NPC GIF**. Connect its server from the plugin's page and sign in.

If you already added NPC GIF as a custom connector, the plugin uses the same server: you get one set of tools, not two.

## What's inside

| Part | What it does | Where it works |
| --- | --- | --- |
| `/npc-gif:setup` | Pick which NPC speaks in this chat and which features are on | Claude, Cowork, Claude Code |
| `/npc-gif:settings` | Change the NPC or the features later in the chat | Claude, Cowork, Claude Code |
| `/npc-gif:play-chess`, `/npc-gif:play-sea-battle` | Start a game you play on the board while your agent works (Standard and Premium plans) | Claude, Cowork, Claude Code |

Everything starts with you: ask for an NPC, a question with buttons or a game, or use a command above. If you ask for a game without naming one, a small card lets you pick, or takes you back to a game where it's your turn. Nothing here makes your agent answer every message in character.

## Links

- Docs: https://npcgif.com/docs
- Pricing and limits: https://npcgif.com/pricing
- Privacy: https://npcgif.com/privacy

## License

MIT. "NPC GIF" and its characters are not covered by the license.
