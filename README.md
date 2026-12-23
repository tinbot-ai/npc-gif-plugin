# NPC GIF for Claude

Reply as a pixel-art NPC. This plugin connects Claude to NPC GIF, so your agent can answer in character with an animated NPC, ask you questions with buttons, and play a game with you while it works.

You need an NPC GIF account (a free one works) with at least one NPC. The plugin signs in with your account.

## Get started

Find **NPC GIF** in Claude's plugin directory and add it, then connect its server from the plugin's page and sign in. It works in Claude on the web, desktop and mobile, in Cowork and in Claude Code.

If you already added NPC GIF as a custom connector, the plugin uses the same server: you get one set of tools, not two.

## What's inside

| Part | What it does | Where it works |
| --- | --- | --- |
| `/npc-gif:setup` | Pick which NPC speaks in this chat and which features are on | Claude, Cowork, Claude Code |
| `/npc-gif:settings` | Change the NPC or the features later in the chat | Claude, Cowork, Claude Code |
| `/npc-gif:play-chess`, `/npc-gif:play-sea-battle` | Start a game you play on the board while your agent works (Standard and Premium plans) | Claude, Cowork, Claude Code |

Everything starts with you: ask for an NPC, a question with buttons or a game, or use a command above. If you ask for a game without naming one, a small card lets you pick, or takes you back to a game where it's your turn. Nothing here makes your agent answer every message in character.

## What the server's tools can do

The plugin connects to the NPC GIF server. These are all the things its tools can change, and they stay inside your own NPC GIF account.

| Action | Tool | What happens |
| --- | --- | --- |
| Save | `save_note` | Keeps a short note for an NPC when you ask it to remember something. Saving under a name already in use replaces the old note. |
| Delete | `delete_note` | Permanently deletes one of an NPC's notes when you ask it to forget something. This can't be undone. |
| Save | `play_async_game` | Starts a game and saves the moves. |
| Share by link | `speak`, `ask`, `play_async_game` | These can return a link to a GIF on the NPC GIF website. Anyone who has that link can see the GIF and read its line. |

The other tools only read or show things: `read_notes`, `list_npcs`, `invite_npc` and `suggest`. The game cards also start games and save your moves when you play on them.

- **Send:** a button you press on a card, such as an answer or Nudge in a game, can post your choice in the same chat. No tool sends email or messages to other people.
- **Delete:** no tool can delete an NPC, a game or your account.
- **Pay and access:** no tool can make a payment, change your plan or change who has access to anything.

You can also see, edit and delete notes on the NPC GIF website.

## More

The docs, pricing and privacy policy are on the NPC GIF website, linked from the plugin's page.

## License

MIT. "NPC GIF" and its characters are not covered by the license.
