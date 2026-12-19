# Woden Tabble: one table, one wire, three games

Status: proposal, 16 December 2026. Nothing here is built or bench-tested. Written from the owner's words and from what the three repositories already do. Copied into this repo on 18 December 2026 from the owner's Drive ("Woden Tabble - one table one wire three games.md") so it is versioned; the only change is the Reignfawn row added under "Since then".

## What it is

The owner's definition: the black massage table, the table screen, and a misty display above it, all in one. The question this answers: how Livloch and Slipwake tie into it, and what the mist has to be.

Short answer: through Lean back. Both games already play themselves while someone watches. The picture goes on the mist, the table screen keeps the controls, and the match is felt through the same cue the Maesage games already send.

## What already exists

| Piece | Where | What it gives the table |
|---|---|---|
| The room | `cmd/tabble` here | Every screen posts its whole presence and hears the whole room. One event stream, nothing stored |
| Roles | `web/index.html` here | `table` (owns Stop and the ceiling), `play`, `watch` (a screen that only shows), `sense` (breath from a phone) |
| The cue | same | `id, x, y, set, kind`. Up to 6 at once. `set` is 0 to 3: hush, wave, wake, knead. Clamped and re-checked on arrival; anything on a no-go zone is dropped |
| Livloch | `stevoblevo/livloch` | Lean back and Dreamwalk play the match unattended. The model reports everything as plain events in `W.fx` (about 55 kinds). Three chair controls: the view, which thread, the fold. Runs with no network |
| Slipwake | `stevoblevo/slipwake`, `tide/` | A `leanback` mode and a Dream ride. A phone controller with a stale-input guard (input older than 900 ms is dropped). Reads a pad |

## The wire stays one wire

No new message. One new role.

- A game joins the room as `role: "game"` and publishes `cues` in the shape the table page already uses.
- The table screen is still the only owner of `stopped` and `ceiling`. A stop silences every cue, whoever wrote it. The game may keep playing as a picture.
- Whatever drives the body (the suit, the table's own cells, a gun) reads one cue list. It never needs to know which game wrote it. This is the contract issue #8 asks for.
- The same clamp runs on a game's cues as on a person's: off the body or on the spine, neck, head or backs of the knees, and it is dropped.
- The table server serves the games from its own address (`/g/livloch/`, `/g/slipwake/`). Same origin, so no certificates to argue with, and it works with the house offline.

Each game then needs one small adapter and nothing else: a table that says which of its events becomes which cue. The shared half (join the room, publish, obey Stop and the ceiling) is one file that lives here.

## Livloch

The adapter is a fourth reader of `W.fx`, beside the renderer, the sound and the HUD. Two lines in `main.js` to hand it the events, one mapping file.

| In the match | On the body (proposal) |
|---|---|
| The valley's length | Low back (home) to shoulders (the Hush end) |
| Left and right threads | Left and right of the spine |
| Middle thread | A mirrored pair close to the spine, never on it, one level lower |
| `wave` (troopers set out) | wave, gliding up that thread's band |
| `hit` on the player's hero, `structdown` | wake, at the spot |
| `redwarn`, `red` (red rain) | hush, everywhere, as a tease |
| `nesschomp`, `flood` | knead, low back |
| `fold` | one sweep across |

Only say what the match says: a cue is sent for an event, never invented between events. Livloch already rumbles a gamepad for two of these (a hit over 30 and the Ness's bite), which is the game's own vote on what deserves to be felt.

Controls on the table screen in Lean back: the three chair controls, as three large buttons, plus Play on to take the hero.

## Slipwake

No event list to read, so the adapter reads the ride's state each frame.

| In the ride | On the body (proposal) |
|---|---|
| The bend of the route (−1 to 1) | wave, sliding left or right across the shoulders |
| Speed | where in wave's 18 to 32 Hz band it sits |
| A lantern passed | one wake tap |
| Braking | knead, low back |

The field names need confirming in `tide/engine.js` before this is built. The phone controller's guard is the rule to copy for anything a phone sends the table: stale input is dropped, not held.

## Since then: Reignfawn

17 December, the owner: Reignfawn is to be the platform for the table concept. See `docs/cue-spec.md`, "Reignfawn", for the mapping. Its hook already exists: `playFeel(kind, x)` in `src/js/play.js`, the one place the valley decides what deserves a rumble.

## The mist: high and dry

What the sources say:

- A fog screen is a thin sheet of fog carried inside slow, non-turbulent air. The inventors' first flow straighteners were drinking straws. Turbulence is what ruins the picture off-axis.
- Dry means droplets under about 10 microns: they stay up and evaporate before they land. Ultrasonic foggers make droplets in the 1 to 10 micron range.
- The commercial unit hangs overhead and pushes the sheet down: a screen about 2 m by 1.5 m from a carrier about 2.3 m wide. Rear projection only. One rental house asks for at least 8,000 lumens and a short-throw lens (0.6 to 1.2).
- A hobby build (Hoverlay II) did it with quiet PC fans and printed flow formers: a fog core between two clean air curtains.
- One patent forms the sheet between a blower on one side and a suction rail on the other, which is the shape a sheet lying flat over a table would need.

What that means here (proposals, none tested):

| Spec | Starting point | Why |
|---|---|---|
| Fog | Ultrasonic, droplets under 10 microns, distilled water only | Dry. Nothing lands on the person, the cloth or the electronics |
| Flow | Slow and straightened (honeycomb or straws), fog between two air curtains | The picture is only as steady as the air |
| Sheet | About 1.0 m by 0.6 m | Covers what someone lying down can see |
| Projector | Short-throw, 1,000 to 2,000 lumens | A fifth of the commercial screen's area, in a dim room. Arithmetic from the rental figure, not a measurement |
| Height | 0.7 to 0.9 m above the face in Lean back. Above 1.1 m over the table, or weather only, when someone is working over the body | Arms through the sheet break it up |
| Return | A suction rail on the far side | Keeps the room dry and the sheet flat |
| Page | A `#mist` view: bright shapes on black, no small text | Black is no light, so black is clear air. Fine detail does not survive fog |

Risks, in order:

1. **Eyes.** Rear projection aims the lens at the viewer through the sheet, and here the viewer is close and lying still. The lens must never sit on the receiver's line of sight. Mount it off-axis, baffle it, and have the light output checked properly before anyone lies under it.
2. **Flat sheets are unproven.** Every source found shows a sheet falling from above or rising from below. A sheet lying flat over a person is the riskiest unknown. Bench the ordinary vertical sheet first.
3. **Water.** An ultrasonic fogger puts whatever is in the tank into the air. Distilled water, drained and dried daily, nothing added.
4. **Noise.** Fans over a massage table. Quiet ones, slow.

## Order of work

1. Write the cue as a spec (issue #8) with `role: "game"` in it. Docs only. **Done on branch `woden-tabble`: `docs/cue-spec.md`.**
2. A `#mist` view of the existing watch screen. Software only; a projector on a bedsheet proves it. **A rehearsal exists: `web/woden.html` (checkpoint 1, 17 Dec), with stand-in games.**
3. The shared adapter, and `cmd/tabble` serving a game folder.
4. Livloch's mapping. Then Slipwake's. Then Reignfawn's.
5. The fog bench: fogger, fans, straws, a small projector. Vertical first.

## Open, for the owner

- In Lean back, is the receiver face up? Face down, they see only the cradle screen, and the mist is for the room.
- Does the mist run along the table or across it?

## Not checked

Everything. No cue has been sent by a game, no fog has been made, no person has lain under any of it. The mappings are guesses to be tuned on a real back, as issue #1 says of every timing here.

## Sources

- Rakkolainen and the fog screen, laminar flow and the straws: https://lemelson.mit.edu/resources/ismo-rakkolainen
- FogScreen described, overhead carrier and screen size: https://transliteracies.english.ucsb.edu/index.html%3Fp=508.html
- FogScreen unit dimensions: https://www.film-tech.com/ubb/f1/t007443.html
- Rear projection, 8,000 lumens, short throw: https://lasershows.net/?p=1917
- Dry fog and the 10 micron line: https://www.dry-fog.com/en/?p=8852
- Ultrasonic droplet sizes (US 7,810,742): https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7810742
- Turbulence and off-axis distortion (US 10,297,031): https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10297031
- Hoverlay II: https://hackaday.io/project/205-hoverlay-ii
- Sheet between a blower and a suction rail (US 5,270,752): https://www.google.ca/patents/US5270752
