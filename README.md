# Hide & Seek — Online 3D Prop Hunt

A browser-based 3D multiplayer Prop Hunt starter game with a real Node.js + Socket.IO server. It does not use bots to fill matches. Private rooms use six-character codes; public matchmaking places players into available public lobbies.

## Run locally

1. Install Node.js 18 or newer.
2. Open a terminal in this folder.
3. Run `npm install`
4. Run `npm start`
5. Open `http://localhost:3000` in your browser. For testing multiplayer on one Wi-Fi network, other players can open `http://YOUR-LAN-IP:3000`.

## Put it online

Deploy this folder to a Node.js host that supports WebSockets (for example Render, Railway, Fly.io, or a VPS). Set the start command to `npm start`. Use the public HTTPS URL to invite friends. The server must remain running for rooms to exist.

## Included in this build

- Real-time Socket.IO rooms, unique six-character room codes, public quick-play, player list, lobby chat, host start controls, and disconnect cleanup / host handoff.
- 2–16 real players per room; server-selected teams; 20-second hide phase; five-minute rounds; 10-second intermission; win conditions and XP awards.
- Five themed procedural 3D arenas: Supermarket, Mansion, School, Neighborhood, and Toy Store.
- 14 object disguises, synchronized movement and transformations, seeker shooting, radar, scanner pulse, flash effect, speed boost, hider decoys, invisibility, freeze, distraction, and dash.
- Desktop keyboard/mouse and basic mobile touch movement controls.

## Important scope notes

This is a playable multiplayer foundation, not a fully production-hardened commercial game. The server is authoritative for teams, room membership, round timing, eliminations, health penalties, and scoring, but movement validation, line-of-sight/physics hit detection, persistence/accounts, payments, voice chat, anti-cheat, robust reconnection tokens, full mobile camera controls, and polished custom art/audio still need production work. Player progress is currently held in room memory and resets when the server restarts. The visual maps are procedurally assembled from simple 3D geometry rather than hand-authored large environments.
