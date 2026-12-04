# 🎭 MaskOff

**The peer-to-peer party card game in your browser.**

### ▶ [Play now: fabio-esposito.github.io/maskoff](https://fabio-esposito.github.io/maskoff/)

No accounts, no installs, nothing to download: open the link on a computer or
phone, host a room and share the code with your friends.

## How it works

1. **Host** a room: choose an avatar and a nickname, pick the decks and the
   rules, then share the 4-character room code or the invite link.
2. Friends **join** with the code (3–8 players; bots can fill empty seats).
3. Every round a **prompt card** with blanks is revealed. Everyone plays the
   funniest **answer cards** from their hand.
4. The round's **Judge** (it rotates) picks the winner, or everyone votes in
   democratic mode. The winning card scores a point.
5. First to the target score wins.

The game is available in English and Italian.

## Peer to peer

The room lives in the browser of the player who hosts it (the Master): it runs
the rules and talks to the other players directly over WebRTC. A small
signalling server is used only to connect the browsers to each other; game
moves and chat travel between the players' browsers. Nothing is stored on a
server, and the room ends when the Master closes it.

Some very restrictive networks (strict corporate firewalls, some mobile
carriers) can block direct connections between browsers. If a friend can't
join, try another network.

## Licence

© 2026 Fabio Esposito. **All rights reserved.** You may play the game on the
official website; any other use needs written permission. See
[LICENSE](./LICENSE).

MaskOff uses open-source software and a font released under their own
licences, listed in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
