# The cue: a spec for suits, tables and games

Issue #8. Status: draft, 18 December 2026. Written from what `web/index.html` and `cmd/tabble` already do, so a suit, a table's own cells or a game can be built apart and still meet. Nothing new is invented here except `role: "game"`, which `docs/woden-tabble.md` proposes.

## The room

- Every screen joins one room (`cmd/tabble`: `/room/presence` to post, `/room/events` to listen; on claude.ai the platform's room stands in).
- A screen posts its **whole presence** each time, never a diff. The server stores nothing.
- Roles today: `table`, `play`, `watch`, `sense`. Proposed: `game`.

| Role | May write | Reads |
|---|---|---|
| `table` | `stopped`, `ceiling`, `cues` (Flip) | everything |
| `play` | `cues`, `hits` | `stopped`, `ceiling`, the table's cues |
| `watch` | nothing | everything |
| `sense` | breath samples (`/sense/samples`) | nothing it needs |
| `game` (new) | `cues` only | `stopped`, `ceiling` |

A `game` never writes `stopped` or `ceiling`. If it does, readers ignore it.

## A cue

```ts
type Cue = {
  id: string;            // at most 24 characters; stable while the cue lives
  x: number;             // -1 (crown of the head) to 1 (soles), along the table
  y: number;             // -0.48 to 0.48, across it; positive is the receiver's left
  set: 0 | 1 | 2 | 3;    // hush 12 Hz, wave 18–32 Hz, wake 40 Hz, knead 28 Hz
  kind: "real" | "decoy"; // real: lit and humming. decoy: lit and flat, a feint on the player
};
```

- At most **6** cues at once. A writer sends its newest six; a reader keeps the last six it is given.
- Readers clamp every field to the ranges above, floor `set`, and treat any `kind` but `"decoy"` as `"real"` (this is `cleanCues` in `web/index.html`).
- A cue off the body, or on a no-go zone, is **dropped**, not moved.
- Humming with no light (the suit teasing the receiver) is the suit's own choice and is not a cue.

## Zones

Named spots on the back, each mirrored left and right (`y` and `-y`):

| Part | x | y | radius |
|---|---|---|---|
| shoulder | -0.59 | 0.125 | 0.066 |
| blade | -0.44 | 0.095 | 0.068 |
| mid back | -0.27 | 0.092 | 0.068 |
| low back | -0.11 | 0.082 | 0.066 |
| hip | 0.07 | 0.088 | 0.070 |
| hamstring | 0.30 | 0.086 | 0.062 |
| calf | 0.64 | 0.076 | 0.052 |
| sole | 0.90 | 0.060 | 0.044 |

## No-go zones

The gun cuts out here, and any cue here is dropped:

| Zone | Rule |
|---|---|
| spine | -0.66 < x < 0 and \|y\| < 0.026 |
| neck | -0.76 < x ≤ -0.66 and \|y\| < 0.07 |
| head | distance from (-0.84, 0) < 0.12 |
| backs of the knees | \|x − 0.5\| < 0.03 and \|y\| < 0.16 |

## Stop and the ceiling

- `ceiling` is 1 to 4 and caps the gun's strength. Only the table writes it.
- `stopped` is latched. While it is true every reader silences every cue, whoever wrote it. A stop from the table's screen is lifted only there.
- A game may keep drawing while stopped. It is then a picture and nothing else.

## Rules for a game

1. Send a cue for an event, never between events.
2. A cue lives at most 1.5 s unless the event goes on (a ford being waded, a ride braking).
3. Stale input is dropped, not held: nothing older than 900 ms is sent (Slipwake's phone rule).
4. The mapping lives in one small table per game. The shared half (join the room, publish, obey Stop and the ceiling) is one file in this repo.

## Mappings (proposals, to be tuned on a real back)

Livloch and Slipwake: see `docs/woden-tabble.md`.

### Reignfawn

The owner, 17 December: Reignfawn is the platform for the table concept. Its hook already exists: `playFeel(kind, x)` in `src/js/play.js` is where the valley decides what earns a gamepad rumble, so the adapter becomes a second reader there. Where the event is on screen sets the side: left of the view is the receiver's left.

| In the valley (`playFeel` kind) | On the body |
|---|---|
| `pay` (a coin dropped) | wave, one tap, mid back |
| `build` | knead, low back, on that side |
| `recruit` | wave, one tap, blade |
| `chest` | wave, a short glide up from low back to blade |
| `wallHit` | hush, a light tap at the hip |
| `wallBreak` | wake at the blade, on that side |
| `steal` (the hush takes coin or crown) | wake at the hip, on that side |
| `crown` | hush, one slow sweep from the shoulders to the low back |

The hour could be the weather over the back the way Maesage already does it (red rain at a raid, night garden at night). Lean back rides by itself, so the receiver can lie still and be told the valley.

Riverdeer (the Lantern Ford, Reignfawn PR #21) would add: wading the ford, a slow wave gliding down the calves for as long as the wade lasts; the keeper's lantern lit, one hush across both blades. Parked until that branch is on 0.9.5.

## Not checked

No game has sent a cue. The coordinates are the page's, not a measured body.
