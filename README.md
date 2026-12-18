# SEHRIYO FTC — BIOBUZZ driving trainer

A browser game for practising driver control in the FIRST Tech Challenge 2026–27 season, **BIOBUZZ**.
It was made by FTC team **Sehriyo** (Sehriyo School, Uzbekistan).

**Play it:** https://mitsuki-1.github.io/sehriyo-ftc-techno/

The game is a single file, `index.html`. It needs no install, no server and no internet connection.
Download it and open it in Chrome, Edge or Firefox.

## What's inside

- A 3D field with real physics (Rapier) and real robot numbers: 9 kg, 312 rpm drive motors, 96 mm wheels.
- BIOBUZZ scoring: hive tips, cells, flowers, garden, LEAVE and PARK in AUTO, ball limit (G407), pinning (G421) and an automatic referee.
- Modes: 2 vs 2 match with a 30 s AUTO, 1 vs 1 duel, and free practice.
- Online play with a friend by room code.
- Bots at three levels, split screen for up to four players, keyboard, gamepad (DualSense, DualShock, Xbox) and touch controls.
- Russian, English and Uzbek.

## Online with a friend

1. One player presses **Online → Create** and tells the 5-letter room code to a friend.
2. The friend opens the same link and presses **Online → Join**, then types the code.
3. The friend's robot is the first blue robot. The host chooses the robots and mode and presses **Start**.

The host's device runs the physics; the friend sends button presses and sees the host's field.
[PeerJS](https://peerjs.com) (0.peerjs.com) only connects the two players; the game data goes directly between the devices over WebRTC.
Online play needs the internet. Everything else works offline.

## Our robot: GoBILDA Starter Bot

The default red robot is our real robot. It has a fixed flywheel with no turret, and it shoots **out of the back**.
The intake also feeds the flywheel. The buttons match our real TeleOp program (`RobotTeleOp.java`):

| Gamepad | Keyboard (WASD side) | Action |
|---|---|---|
| Left stick / right stick | W S / A D | Drive / turn |
| R2 | R | Intake in |
| R1 (hold) | Space | Spin up the flywheel and feed balls once it is ready |
| ○ | C | Lever mode: each R1 press turns shooting on or off |
| △ | E | Keep the flywheel spinning |
| D-pad ↑ / ↓ | 2 / 1 | Flywheel power ±5% (hold to repeat) |
| D-pad ← / → | 3 / 4 | Flywheel power 100% / 30% |
| L2 | F | Spin 360° in place |
| □ | X | Unjam: intake runs backwards |
| ✕ | Q | Swap front and back |
| L1 | Z or Shift | Slow mode |

Every key can be changed in **Controls**.

### AUTO, the same as on the real robot

The AUTO strategy **Like RobotAuto** (default for the first red robot) runs the route of our real `RobotAuto.java`, computed from the official field drawing:

1. Start with the intake against our drivers' wall, 32 cm from its middle toward the audience, rear aimed into the raised hive cell (the flower tube at 61 cm leaves no more room).
2. Shoot the 4 preloaded balls (about 1.3 m to the cell).
3. Back off 60 cm (a partner may stand at the wall between us and the zone), turn right 90°, drive 1.23 m, turn left 90°, drive 50 cm toward the wall.
4. The robot ends partly in the loading zone and not touching the wall: PARK 5 + LEAVE 3.

In the game the whole route takes about 12 of the 30 seconds.

The other robots (Vector T with a turret, Pulse with a belt, Atlas with a lift) are training opponents.

## Credits

Built with [three.js](https://threejs.org) r170 and [Rapier](https://rapier.rs) physics.
FIRST® and FIRST® Tech Challenge are trademarks of FIRST. This is an unofficial fan-made trainer.
