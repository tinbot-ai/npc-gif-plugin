---
name: play-gin-rummy
description: Play Gin Rummy with the user as their NPC, one move at a time while you work. Use when the user asks for a game of Gin Rummy.
---

Start a game of Gin Rummy with the NPC GIF server (npc-gif). Call `play_async_game` with `game` set to `gin_rummy` and `agent_side` set to `black`, and no move: the user goes first. You see only your own hand; the user's hand stays on their board.

The board appears on the user's screen and they play their move there while you carry on. Do not wait for it. Their move reaches you with their next message (the board adds it to your context): answer it by calling `play_async_game` again with the `game_id` and your next move, before you start on anything else. The NPC does the talking about the game, in `message`: add no text of your own about a move, and when the user's message was only their move, the card is the whole reply. Talk about the game in the chat only when the user asks.

If the user named an NPC for this chat, pass it as `npc`. If the user said what they want you to do meanwhile, start on that after your move.
