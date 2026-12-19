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
| ○ | C | Keep the flywheel spinning (on / off); once it is up to speed R1 feeds at once |
| △ | E | Staging on / off: while on, the flywheel turns slowly and the intake gives a short push (with a little release) every 0.4 s, so 3–4 balls move up without jamming; with a spun-up flywheel the balls go out one by one |
| Create | G | Lever mode: each R1 press turns shooting on or off |
| D-pad ↑ / ↓ | 2 / 1 | Flywheel power ±5% (hold to repeat) |
| D-pad ← / → | 3 / 4 | Flywheel power 100% / 30% |
| L2 | F | Spin 180° in place |
| □ | X | Unjam: intake runs backwards |
| ✕ | Q | Swap front and back |
| L1 | Z or Shift | Slow mode |

Every key can be changed in **Controls**.

### AUTO, the same as on the real robot

The AUTO strategy **Like RobotAuto** (default for the first red robot) runs the route of our real `RobotAuto.java`, computed from the official field drawing:

1. Seen from your own drivers' station: the intake touches your wall, the flywheel faces the field, the robot center is 97 cm to the RIGHT of the wall's middle (behind the flower tube). For red that is toward the audience, for blue toward the far wall.
2. Turn 24° left so the rear points into the open end of the raised hive cell (about 1.4 m away). The cell already holds 3 nectar, so 3 more balls tip the hive.
3. Shoot the 4 preloaded balls: HIVE TIP 20.
4. Back off 66 cm, turn right, drive 1.62 m (80 cm from the wall, clear of a partner robot), turn left, drive 50 cm toward the wall.
5. The robot ends partly in the loading zone and not touching the wall: PARK 5 + LEAVE 3.

In the game the whole route takes about 15 of the 30 seconds; in a 2 vs 2 match the alliance scores 31 in AUTO.

### AUTO with two tips (default)

The default AUTO strategy, **two tips**, follows the `МАТЧ: 2 ПЕРЕВОРОТА` plan of `RobotAuto.java`:

1. Shoot the 4 preloads from the start: 3 nectar + 4 pollen tip the hive (+20).
2. Ride along our wall into the corner and collect the 3 balls lying at the audience wall (the 4th lies too close to our wall).
3. Drive through the middle of our half to the far end and shoot them into the second cell, which is now raised and empty.
4. Stay in the loading zone, off the wall: PARK + LEAVE. The route takes about 26 s in the game.

The empty second cell needs 8 balls, so the second tip comes when the partner adds its own 4–5 balls. In a 2 vs 2 bot match with a shooting partner the alliance scores up to 51 in AUTO; without that help our robot still scores 28 and leaves 3 balls in the second cell for TELEOP.

The other robots (Vector T with a turret, Pulse with a belt, Atlas with a lift) are training opponents.

## Credits

Built with [three.js](https://threejs.org) r170 and [Rapier](https://rapier.rs) physics.
FIRST® and FIRST® Tech Challenge are trademarks of FIRST. This is an unofficial fan-made trainer.
