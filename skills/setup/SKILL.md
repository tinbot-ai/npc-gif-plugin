---
name: setup
description: Set up NPC GIF for this chat - pick which NPC speaks and which features (interactions and games) are on. Use when the user asks to set up an NPC or to start using NPC GIF.
---

Call the `session_onboarding` tool of the NPC GIF server (npc-gif). It shows a panel where the user picks the NPC that speaks in this chat and switches features on or off.

Do not wait for it: their choice reaches you with their next message, in your context ("NPC GIF setup for this chat: speak as NPC ... Features on: ..."). When you use NPC GIF after that, pass that NPC as `npc` and use only the features they left on. `speak` is always on.

If the host cannot show the panel, the tool's result lists the NPCs and features: ask the user in chat instead.
