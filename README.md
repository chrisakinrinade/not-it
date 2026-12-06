# Tag!

A 2–8 player LAN tag platformer. Your Mac runs the server; everyone (including you) plays in a browser.

## Run

```bash
npm install   # first time only
npm start
```

The server prints the URLs to share, e.g. `http://192.168.1.23:3000`. Everyone on the same Wi-Fi opens that URL.
If macOS asks whether to allow incoming connections for `node`, click **Allow**.

## Play

- Enter a name and **Join**. Once 2+ players are in, anyone can press **Start game**.
- Any joined player can pick the game mode, the map (Meadow, Starry Night, Sunset Canyon, and the bigger Frosty Peaks, Jungle Ruins, Lava Caverns, Coral Reef, Candy Clouds and Neon City, marked **BIG**) and round length (10–180 seconds in 5s steps, set with +/− buttons or a slider; default 60s) in the lobby.
- **Classic tag**: a random player starts as **IT**. Touch someone to make them IT. Whoever is IT when the clock hits 0 loses.
- **Hot potato** 🥔: whoever is IT holds a potato with a burning fuse (5–15s, set with the same seconds picker in the lobby; press and hold +/− to step quickly, or drag the slider). Passing it on by tagging someone resets the fuse. When it runs out, the holder is knocked out and the potato goes to the nearest player left, who is frozen for a 3s countdown while everyone scatters. The last one standing wins (and is the only one who gets a 🏆). The fuse ticks faster as it burns down.
- **Infection** 🦠: one random player starts as IT, and anyone they tag joins the IT team (frozen for 1s first), so the chasers keep multiplying. Everyone scores points, and most points wins (ties share a place, and everyone in 1st gets a 🏆): up to 100 for the share of the round you stayed free, +50 for making it to the end uncaught, +20 for every catch you make (so it's worth chasing once you're caught), and +150 for the player who started as IT if everyone gets caught. The results show each player's place, when they were caught, their catches and their points, with the scoring rules underneath. The HUD shows how many survivors are left and how big the IT team is. A shield blocks one infection.
- **Team tag** 🔴🔵 (4+ players): the game splits everyone into random **red** and **blue** teams (one team gets the extra player if it's an odd number), with red starting on the left and blue on the right. Each team has its own **IT**, marked with a badge in its team color, and everyone has a team-colored ring underfoot. Each IT scores a point for its team by tagging a player on the other team. ITs can't tag each other, and tagging doesn't change who's IT. A tagged player stays on their team, frozen for 1s, and then can't be tagged again for 2s. The score sits either side of the clock. When time's up the team with more tags wins (everyone on it gets a 🏆), and an even score is a tie. If an IT leaves, a random teammate takes over, and if a whole team leaves, the round ends.
- Knocked-out players, and anyone who joins mid-round, watch the game: the camera follows IT, or drag the view (touch/mouse) or use the arrow keys to look around. **Follow** snaps back to IT.
- A newly tagged player is frozen for 1s, and the tagger can't be tagged straight back for 2s.
- Keyboard: ← → to run, ↑ or Space to jump (WASD also works). Tap jump for a short hop, hold for a high jump.
- **Dash** (Shift or ↓; ≫ button on touch): on the ground it's a fast, low slide (handy for slipping past IT); in the air it's a short level burst across gaps. 1.5s cooldown, shown as a ring on the button / meter in the corner. Jump out of a slide to keep its speed.
- iPhone/iPad: play in landscape with the on-screen ◀ ▶, ⤒ and ≫ buttons. Tip: Safari → Share → *Add to Home Screen* gives a full-screen view.
- Moving platforms (studded, with a dashed rail showing their path) carry you along when you stand on them: an elevator and a top shuttle on Meadow, twin sky shuttles on Starry Night, a raft across the top of Sunset Canyon, two shuttles on Frosty Peaks, a lift up the temple plus a canopy glider on Jungle Ruins, twin lift shafts and a drifting smoke cloud on Lava Caverns, bobbing jellyfish and a sweeping current on Coral Reef, a cotton-candy cloud and two gumball lifts on Candy Clouds, and a tower elevator, sky tram and crane hook on Neon City.
- Jump pads (red-capped springs) launch you about four levels straight up: two on Meadow, a "tower express" up the middle of Starry Night, one by each wall in Sunset Canyon, two extra-strong wall pads on Frosty Peaks, two on Jungle Ruins, wall pads plus an "eruption" pad on top of the volcano in Lava Caverns, a big geyser under the shipwreck in Coral Reef, bouncy gumdrops all the way up to the cherry on Candy Clouds, and two street pads in Neon City.
- **Power-ups**: one appears on a random ledge 5s into the round, and a new one appears elsewhere 8s after each pickup. Anyone can grab them, IT included. It's randomly one of:
  - **Speed boots** 👟 (gold bubble): run 50% faster for 6s, with a gold speed trail.
  - **Wings** 🪽 (sky-blue bubble): for 8s you can jump once more in mid-air. The double jump recharges every time you land, and you get little flapping wings plus a puff of feathers when you use it.
  - **Invisibility cloak** 👻 (purple bubble): for 5s you're completely invisible to other players: no body, name, IT badge, trail or off-screen arrow, and jump pads, portals and traps don't react visibly when you use them. You see yourself see-through.
  - **Shield** 🛡️ (teal bubble): a glowing bubble that blocks the next tag that hits you, then pops and bounces you away. It has no timer, so you can hold it until it's needed, and the tagger can't touch you again for 1s. Nobody becomes IT and a hot potato's fuse keeps burning. It doesn't stop the potato being handed to you after an explosion, since that isn't a tag. An invisible player's shield pops unseen to everyone but the two players involved.
- **Traps** (all the big maps): sticky puddles of slush, mud, magma, seaweed, caramel or oil with a snail on them. Step in one and you run, slide and air-dash at half speed while you're in it and for 3s after you leave it. A 🐌 timer shows how long is left.
- Black-hole portals come in linked pairs (same color = linked). Neon City has three pairs of "subway" portals. Touch the middle of one to pop out of the other with your speed intact (jump over it to avoid it).
- **Free roam** 🌿: pick **Free roam** in the lobby's game mode buttons to see every free roam session that's running, who's in it and on which map. **Join** one, or pick a map and press **Start free roam** to start your own (you can go solo). There's no clock and nobody is ever IT; pads, portals, traps and power-ups all still work. Free roam runs alongside the main game, so several sessions and a round of tag can all be going at once (up to 8 players each). **Leave free roam** (top right) takes you back to the lobby, and a session ends when its last player leaves.
- People who join mid-round watch and play from the next round.
- After each round a scoreboard shows everyone's time as IT, tags made, and session wins (🏆). Everyone except the loser gets a win. Wins are kept by name until the server restarts.
- Sound effects for tags, jumps, landings, traps, the 3-2-1-GO countdown and the last 5 seconds.
- Music: a chill lobby loop, four upbeat in-round tracks (one picked at random each round, never the same twice in a row, and everyone hears the same one) that speed up in the last 10s, and a win/lose jingle. Toggle with the 🔊 button or **M**. It plays on iPhone even with the silent switch on.

## Code

- `server.js` runs the game: static files, WebSocket, physics, and tag rules at 60 ticks/s. Tuning constants are at the top.
- `public/client.js` handles the lobby UI, input (keyboard and touch), and canvas rendering with snapshot interpolation.
- `public/characters.js` draws the cartoon characters.
- `public/maps.js` draws each map's theme (sky, scenery, platforms, portals). Map layouts live in `MAPS` in `server.js`; a map can set its own `world` size.
- `public/music.js` generates the chiptune music with the Web Audio API (no audio files).

`ROUND_SECONDS=20 npm start` sets the starting round length (any number of seconds, handy for testing). The lobby limits are `ROUND_MIN`/`ROUND_MAX`/`ROUND_STEP` and `FUSE_MIN`/`FUSE_MAX` in `server.js`. `PORT=4000 npm start` changes the port.
