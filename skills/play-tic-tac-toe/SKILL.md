---
name: play-tic-tac-toe
description: Play Tic-tac-toe with the user as their NPC, one move at a time while you work. Use when the user asks for a game of Tic-tac-toe.
---

Start a game of Tic-tac-toe with the NPC GIF server (npc-gif). Call `play_async_game` with `game` set to `tic_tac_toe` and `move` set to your first square, such as b2. If you are unsure what is legal, call it without a move first: the answer lists the legal moves.

The board appears on the user's screen and they play their move there while you carry on. Do not wait for it. Their move arrives as a short chat message ("Tic-tac-toe game ...: I played ..."), or at the latest with their next request: answer it by calling `play_async_game` again with the `game_id` and your next move, before you start on anything else.

If the user named an NPC for this chat, pass it as `npc`. If the user said what they want you to do meanwhile, start on that after your move.

If NPC GIF has no `play_async_game` tool, games are not open on this account yet: say so, and offer a plain NPC reply with `speak` instead.
