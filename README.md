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
| `/npc-gif:play-chess`, `play-checkers`, `play-tic-tac-toe`, `play-crazy-eights`, `play-go-fish`, `play-blackjack`, `play-word-duel` | Start a game you play on the board while your agent works. Type `/npc-gif:play-` and press Tab to see them all | Claude, Cowork, Claude Code |
| Session start hook | Tells your agent NPC GIF is here, so it shows a small **Set up an NPC?** card with its first reply | Claude Code, Cowork |
| Prompt hook | Lets your agent show **Play a game while you wait?** (or **It's your turn**) before a long task. It decides when: quick answers get no card | Claude Code, Cowork |

Your agent decides when an NPC reply fits. Nothing here makes it answer every message in character.

Games are in early access and not yet open on every account.

## Links

- Docs: https://npcgif.com/docs
- Pricing and limits: https://npcgif.com/pricing
- Privacy: https://npcgif.com/privacy

## License

MIT. "NPC GIF" and its characters are not covered by the license.
