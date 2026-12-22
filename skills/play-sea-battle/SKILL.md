---
name: play-sea-battle
description: Play Sea Battle with the user as their NPC, one move at a time while you work. Use when the user asks for a game of Sea Battle (Battleship).
---

Start a game of Sea Battle with the NPC GIF server (npc-gif). Call `play_async_game` with `game` set to `sea_battle` and no `move`: the user places their ships on the board and fires first. Your fleet is placed for you. Your moves are shots, a square from a1 to h8 such as c5. You see only your own fleet and where your shots landed; the user's fleet stays on their board.

The board appears on the user's screen and they play their move there while you carry on. Do not wait for it. Their move reaches you with their next message (the board adds it to your context): answer it by calling `play_async_game` again with the `game_id` and your next move, before you start on anything else. The NPC does the talking about the game, in `message`: add no text of your own about a move, and when the user's message was only their move, the card is the whole reply. Talk about the game in the chat only when the user asks.

If the user named an NPC for this chat, pass it as `npc`. If the user said what they want you to do meanwhile, start on that once the board is up.
