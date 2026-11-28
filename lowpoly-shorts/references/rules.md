# 30 mistakes that already happened

Collected over ~200 low-poly shorts. Read before every new short and copy into the project's `RULES.md`.

## Character
1. Hero built from code primitives (boxes, spheres) looks bad. Use a finished rigged model.
2. Random animation clip that only roughly fits the sentence. If the narrator says "nine stepovers", show exactly that, readable, on the word. No clip fits → build a pose sequence.
3. Hands that should hold something float next to it. Measure the hand bone and attach the prop to it.
4. Hero just stands next to objects. He must act, fail, react.
5. Same face the whole video. Swap expressions on key words.
6. Extras without faces look like mannequins. Give each one its own face.
7. Figures stand inside walls or float above the floor. Feet on y=0, check in the contact sheet.

## Camera
8. Camera moves too fast for the human eye. Fast moves only short, then a hold.
9. Faces need 0.6–0.8 s of stillness to be read.
10. Same angle 4 shots in a row feels static. At least 6 different angles.
11. Hook camera stands still. The first shot must move.
12. POV shots make actions unreadable. Use POV before or after the action, show the action itself with full body + ball.
13. Camera inside a wall in small rooms. Clamp the camera inside the room bounds.
14. Cranes and arcs over ~30° in 2 s cause motion sickness.

## Edit and timing
15. Shots on fixed seconds break when the voice is re-recorded. Anchor shots to words.
16. Explaining the rules at the start. Start in the action, explain each rule when it matters.
17. Linear story. Build ups and downs, a twist every 8–10 s.
18. Long ending after the payoff. Cut right after the last line or loop to the start.
19. Nothing said is shown "a bit later". Everything said is on screen on the word.

## Sound
20. Voice cut with hard gates clicks at sentence ends. Cut silence below −45 dB, 50 ms tail, 70 ms fade.
21. Music ducking jumps sound bad. Keep music constantly ~12–16 LU under the voice.
22. SFX louder than the voice.
23. Telegram-style voice with gaps. Write connected sentences, no long pauses.
24. Synthesized crowd, rain, applause sound fake. Use recorded SFX.

## Look and render
25. Flat photo textures for stadium crowds flicker. Build crowds as 3D rows of block people.
26. Too many colors in one scene confuse at first glance. One color world, max 2 accent colors.
27. First frames black or flickering with several render workers. Render with 1 worker or warm up the scene before frame 0.
28. High-res textures break the PS1 look. 64–256 px, nearest filter.

## Process
29. Many reviewer rounds before the first look. Show a rough cut after ~15 min, polish after.
30. Forgetting why something broke. Every mistake becomes one line in `RULES.md`.
