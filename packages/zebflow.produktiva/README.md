# Produktiva

A small online 3D world built entirely in Zebflow: an island with a walled
village, a forest, a farm, a hill and a port, shared by everyone who opens it.
Walk around, fight what lives in the forest, gain experience and levels, and
come back later to where you stopped.

It is an example of what one Zebflow project can hold: three.js pages, a
server loop running twenty times a second over WebSocket rooms, and a Sekejap
database for progress and game data.

## Play

Open `/produktiva`, then **Enter the island**.

- Click the scene to look around (Esc gives the mouse back).
- WASD or the arrow keys walk; Shift runs.
- Click, or press Space, to swing your staff.
- C opens your stats; M opens the map.

## What is in it

- **Enemies.** Wolves in the forest west of the village, wild boars on the
  farm, stone spirits on the Hill at night. They wander, chase whoever comes
  close, give up when led too far from home, and come back after they fall.
- **Experience and levels.** The next level needs 100 × level^1.5 experience.
  Each level restores your health and gives 3 points.
- **Points.** Strength adds damage, Vitality adds health, Agility adds speed.
- **Falling.** At no health you wake in the market square, keeping all your
  experience.
- **Saved progress.** Each browser keeps a random traveller id; position,
  level, experience, points and health are saved in Sekejap.

The server decides everything: the browser only says what the player did.
Movement is checked for speed, and damage, experience and levels are worked
out in the room's tick pipeline.

## After installing

Open `/produktiva`.

The island needs WebSocket rooms, which a new project has off. A Zebflow
that switches on what a package needs lists **Surfaces switched on: ws** in
the install review and does it for you. If your install review does not
list it, switch them on yourself: Settings → Addressing → WebSocket rooms.

## Make it yours

- **Enemies** are rows in the Sekejap table `produktiva_enemy_kind`: name,
  health, damage, experience, speed, the zone they live in, how many, whether
  they walk only at night, and how long they take to come back. Change a row
  and the next traveller who arrives brings the new values into the room.
- **Progress** is in `produktiva_player`, one row per traveller.
- **The server loop** is `pipelines/produktiva/ws-tick`; joining and leaving
  are `presence-in` and `presence-out`.
- **The world** is drawn by `pages/produktiva/world/`: the map, buildings,
  trees, people, enemies (`foes.ts`) and the staff (`weapon.ts`).

## Known limits

- There is no sign-in yet: progress belongs to the browser it was made in.
- Progress is saved when you leave, every ten seconds, and at once on every
  level, point spent and fall. On a Zebflow whose rooms clear their state
  before the last traveller's leave step runs, that last save is skipped,
  and at most a few seconds of walking are lost.

## Licence

MIT: see `LICENSE.md`. Use it, change it, and build on it.
