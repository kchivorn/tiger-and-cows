# Tiger and Cows

A 4x4 two-player board game. Four tigers start in the corners; the cow side places 12 cows one at a time, then moves them. Tigers eat cows by jumping over them. Tigers win by eating all the cows; cows win when no tiger can move.

Play it at https://kchivorn.github.io/tiger-and-cows/

- **Same screen:** two people take turns on one device.
- **Against the computer:** pick Easy, Medium or Hard and a side under "Play the computer". The computer uses a time-limited minimax search (alpha-beta with a transposition table).
- **Online:** pick a side under "Play online" and send the link to a friend. Uses [PeerJS](https://peerjs.com) (WebRTC) with its free public connection service. `peerjs.min.js` is PeerJS 1.5.5, MIT licensed (see `peerjs-LICENSE.txt`).
