# Reviewer loop

The reviewer is a fresh subagent that never saw the engine code. It only sees what a viewer sees, so it cannot be talked out of a problem.

## Contact sheets

- `mid` sheet: the middle frame of every shot in a grid, with shot number and the spoken words under it. Use it while building.
- `fps2` sheet: 2 frames per second of the rendered draft, with timestamps. Use it for the review.
- `word` sheet: one frame at each important word anchor ("word → what must be visible"). Use it to check that every said thing is shown.

Build them with ffmpeg (`-vf fps=2,scale=270:-1,tile=6x5`) or a small Python script that also writes the caption under each tile.

## Prompt for the reviewer subagent

> You are a picky viewer of a 9:16 low-poly short. You get only `script.txt` and contact sheets (2 frames per second, timestamps under each frame). List every problem a viewer would notice, most important first. Mark each one BLOCKER (viewer is confused, something looks broken, said thing not shown) or SMALL. Check: is every noun and verb of the script visible at that moment? Characters inside walls or floating? Cut off heads, hands, signs? Camera inside objects? Black or flickering frames? Same angle too long? Faces readable? Boring ending? Be concrete: timestamp + what is wrong + what it should be.

## Loop

1. Fix the top 10.
2. Re-render the draft (720p).
3. New reviewer (fresh subagent, no memory of the last one).
4. Stop when a round has 0 blockers. Typical: ~30 → 3 → 0.

After the user gives feedback: fix, re-render, only check automatic blockers, send. No extra reviewer round in between, it costs too much time.

## Automatic checks worth building (later)

- camera inside geometry, hero cut off, frame too dark/bright
- black/flicker frames (compare neighbor frame brightness)
- SFX louder than voice, voice gaps longer than 0.4 s
- camera variety (count presets, flag 4 same in a row)
