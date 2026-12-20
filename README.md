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
Like the real robot it holds **4 balls**: the intake does not take a fifth (the other models hold 8).
The intake also feeds the flywheel. The buttons match our real TeleOp program (`RobotTeleOp.java`),
and the robot drives, spins up and shoots the same way as in our 3D trainer `duel.html` (its plain motor and wheel model, no battery sag):

| Gamepad | Keyboard (WASD side) | Action |
|---|---|---|
| Left stick / right stick | W S / A D | Drive / turn |
| R2 | R | Intake in (in reverse mode: intake backwards) |
| R1 (hold) | Space | Spin up the flywheel and feed balls once it is ready (in reverse mode: flywheel backwards) |
| ○ | C | Keep the flywheel spinning (on / off); once it is up to speed R1 feeds at once |
| △ | E | Slow flywheel on / off: the flywheel keeps turning at 20%, balls do not fly out, and R1 then feeds after 0.8 s instead of 1.2 s |
| Create | G | Lever mode: each R1 press turns shooting on or off |
| D-pad ↑ / ↓ | 2 / 1 | Flywheel power ±5% (hold to repeat) |
| D-pad ← / → | 3 / 4 | Flywheel power 100% / 30% |
| L2 | F | Reverse mode on / off, for a stuck ball: R1 runs the flywheel backwards, R2 the intake, nothing runs forward. Press L2 again for normal mode |
| R3 | U | Spin 180° in place |
| □ (hold) | X | Flywheel and intake backwards at once, in any mode |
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

The default AUTO strategy, **two tips**, follows the `МАТЧ: 2 ПЕРЕВОРОТА` plan of `RobotAuto.java`. Our robot tips the hive twice on its own:

1. Shoot the 4 preloads from the start (the flywheel spins from the first second): 3 nectar + 4 pollen tip the hive (+20).
2. Turn to the flower tube by our wall, 39 cm away, and pull its 4 pollen.
3. Drive out to a corridor 80 cm from our wall (clear of the partner), along it to the far side, and shoot the 4 balls into the second cell, which is now raised and empty.
4. Pull the 4 pollen of the far flower at the far wall on our half, back off 20 cm and shoot them: the second tip (+20).

It takes about 27 of the 30 seconds. The robot ends near the far flower, off the wall: LEAVE, but no PARK. In bot matches it scored 43 alone and up to 51 with a partner, with two tips in 8 of 9 runs. The partner should stay off our two flowers and our corridor until the route is done.

The other robots (Vector T with a turret, Pulse with a belt, Atlas with a lift) are training opponents.

## Credits

Built with [three.js](https://threejs.org) r170 and [Rapier](https://rapier.rs) physics.
FIRST® and FIRST® Tech Challenge are trademarks of FIRST. This is an unofficial fan-made trainer.
