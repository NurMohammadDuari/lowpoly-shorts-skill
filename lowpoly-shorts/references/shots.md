# Shots, camera, timing

## Shot format

```js
export const shots = [
  { from: "Your",          // word anchor (first match after the previous shot); or start/end in seconds
    set: "pitch",          // which set
    hero: { clip: "Run", speed: 1.2, pos: [0, 0, 0], rotY: 180, pose: "shock", face: "scream" },
    extras: [{ kit: "referee", clip: "Idle", pos: [2, 0, 1], rotY: 200 }],
    props: [{ type: "sign", lines: [["90:00", 120, "#ff0"]], at: [0, 2.5, 1], tw: "minute" }],
    cam: CAM.lowAngle({ fit: "hero", push: 0.85 }) },
  { from: "sweats", cam: MOMENT.realisation(), hero: { clip: "Idle", face: "shock" } },
];
```

- A shot ends where the next one starts. Aim for 1.5–2.5 s.
- `from` uses the word timestamps, so a re-recorded voice keeps the edit.
- Props can also appear on a word: `tw: "minute"`, disappear with `untilW`.

## Axes (write them down once, they cause most bugs)

- Hero `rotY 0` looks to +Z, `rotY 180` looks to −Z.
- Camera `yaw 0` stands at −Z and looks to +Z (sees the face of a hero with `rotY 180`).

## Camera auto-fit

`fit` targets: `"hero"`, `"upper"`, `"head"`, `"legs"`, `"bone:handR"`, `"extra:0"`, or `[x, y, z, radius]`. The function reads the real bone positions (works for lying figures too) and computes the distance for the vertical frame.

Options: `yaw`, `pitch`, `push` (distance factor at shot end, 0.85 = move in), `drift` (degrees of orbit over the shot), `pad`, `fov`, `roll`, `shake`.

## Presets to build (start with these 12)

| Preset | Use |
|---|---|
| `crashZoom({at:"word"})` | hook, shock |
| `craneDown` / `overheadDrop` | hook, establishing |
| `lowAngle` | hero looks powerful or dumb |
| `dollyZoom` = `MOMENT.realisation` | "wait…" moment |
| `MOMENT.punchline` | reaction close-up, holds still |
| `MOMENT.fail` | missed shot, fall |
| `MOMENT.impact` + `mod.hit` | ball contact, crash, short shake |
| `chase` / `leadTrack` | running, escape |
| `ots` | dialogue |
| `pov` | every "you" |
| `tableau` | lying on the ground, wide |

Rules: at least 6 different angles per short, never the same angle 4 shots in a row, the hook camera moves, fast moves only short and followed by a hold, faces stay still for 0.6–0.8 s.

## One-take mode (later)

Field `cont: true` on a shot: camera, position and animation glide from the end of the previous shot instead of cutting. Good for chases and POV escape shorts.
