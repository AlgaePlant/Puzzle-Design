# Progress

Last updated: Mon Dec 07 2026

## Where things are

- `plan.md` — Playtest 2 is Steps 4–7. Steps 4, 5 and 6 are **(done)**;
  Step 7 (the playtest itself) has not been run. "Later" holds manual
  pairing, the visitor crossing, automatic proximity, and cat-hears-the-pop.
- `sketch.js` — the Playtest 2 build: room join, panel claim (1–4), four
  framed panels (**balloon · cat · cactus · person**), a balloon that crosses
  one seam when a player taps that side of the screen, the cat's reaction,
  the cactus pop, and the reset. Plus two testing switches, `?panel=N` and
  `?debug` (see the end).
- `index.html` — p5 2.2.3, compatibility shim, p5-phone 1.16.1.
  **It still loads `sketch.js?v=playtest2`, the same URL the phone cached for
  the step 5 build.** Bump it to `playtest3` before the playtest or the phone
  can serve the old script, which looks like "the animations don't play".
- `assets/` — your exports (2732 × 2048 GIFs and PNGs), the phone-sized
  stills (`panel-cactus.png`, `panel-person.png`), the two frame strips
  (`balloon-strip.png` 8 frames, `cat-strip.png` 5 frames) and
  `strips.json`, which holds each strip's frame grid and its anchor in panel
  coordinates.
- `panel-balloon.png` and `panel-cat.png` are no longer used: panels 1 and 2
  are drawn from the strips now. They are kept as a reference.
- Working tree is clean, committed up to `e3ac5dc build step 6`.

## What works, and how it was checked

- **Room join and panel claim** — verified on phones in Playtest 1, and in
  the in-app browser since. The room hands each phone a different panel.
- **Claim restore after a phone hides its page** — a phone leaves the room
  when its screen locks or the app is switched, and the room prunes its
  panel. It now re-registers on reconnect unless another phone has taken the
  number. This was the fix that made tapping work again after a screen lock;
  checked by wiping `shared.panels` and watching the entry return.
- **Four stills** — checked on your phones: the balloon and cat sizes were
  right; the cactus and person were resized to 2/3 of the panel height and
  checked in a phone-accurate composite.
- **One seam, aimed by tap** — checked on your phones: tapping the right half
  sends the balloon to the next phone; it leaves one edge and enters the far
  edge of the neighbour, with the receiver waiting 120 ms.
- **Cat reaction** — checked in the browser: arrival starts the sequence
  (5 frames forward at 170 ms, hold 1 s, then the frames run backwards over
  400 ms). Verified at frame 3 and back at sitting. **Not yet checked on a
  phone.**
- **Cactus pop and reset** — checked in the browser: 180 ms beat after
  arrival, a 360 ms burst in the balloon colour, then at 2.6 s the room puts
  a fresh balloon back on panel 1 with no animation. **Not yet checked on a
  phone.**
- **No console errors** in any of the three tabs during the step 6 check.

## Known limitations

- **No position sensing.** The tap chooses the direction; the table does not.
  Swapping two phones changes which drawing is where, but not where the
  balloon goes. This is the open design question, not a bug.
- **The person panel does nothing.** It is scenery in this round.
- **Only the holder can tap**, so whoever holds the balloon narrates. Three
  players can end up watching one player.
- **The cat holds the balloon after reacting.** If the cat's player does not
  realise they can pass it on, the trip stalls there.
- **A phone that leaves mid-trip** takes the balloon with it until it comes
  back or another phone claims that panel.
- **The reset always targets panel 1**, even if no phone holds panel 1.
- **The float's bob is large** (~16% of the screen height). The 0.16 lift
  clears the cat's head at frame 0, but at the bottom of the bob the balloon
  drifts onto the head. Either raise the lift or re-cut the strip with the
  frames aligned.
- **Panel numbers follow join order**, so which player gets the balloon
  changes per session. Write the mapping down before a playtest.
- A fifth phone repeats panel 1. The QR card only appears on a laptop.
- Assets are already cropped at panel scale. Regenerating them is outside
  the repo (the generator scripts lived in the temp folder): re-writing
  `strips.json` means re-writing the strips too, or the art will land in the
  wrong place.

## Decisions made this round

- **Framed animations replace the code-drawn panels.** The still is frame 0,
  so "waiting" and "reacting" share one drawing.
- **Tap the left half to send the balloon left, the right half to send it
  right.** No arrow and no number on screen; the tap is the input.
- **p5 2.2.3 does animate GIFs** (`numFrames`, `setFrame`, `pause`, `play`),
  but the uploads were 2732 × 2048: 179 MB and 112 MB decoded. They were cut
  into strips at panel scale instead — 10.2 MB for the balloon, 8.2 MB for
  the cat, about 19 MB per phone at worst.
- **The pop is drawn in code**, because there is no pop art.
- **The cat sits back up** after a second instead of holding the crouch.
- **Automatic proximity is not in this round.** Assessed: declared order on
  the laptop (1–2 h, must be re-declared after a swap), per-phone neighbour
  picking (tedious, easy to misroute), accelerometer bump (flaky), laptop
  camera reading the row (half a day, the only automatic option), acoustic
  distance matrix (research). BLE is not available in iOS Safari.
- **Finish Playtest 2 as built before adding order detection.** The playtest
  is what says whether position is worth the work.

## What's next

1. **Bump `?v=playtest2` to `playtest3`** and deploy, then hard-reload the
   phones. Without it the phone may run the step 5 script and the cat will
   not move.
2. **Run Playtest 2.** One instruction only: "these four phones are one
   picture, play with them." Nothing about tapping.
3. **Watch for, in order:** time to the first unprompted tap; whether anyone
   realises only the holder can send it; whether the cat's player notices the
   reaction and passes the balloon on; whether anyone aims at the cactus on
   purpose; whether the balloon ever goes left; whether anyone moves a phone
   and expects the balloon to follow; whether anyone mentions the person.
4. **Ask afterwards, open first:** "what just happened?", "tell me the story
   of the balloon", "did you expect it to go to that phone?", "if the phones
   could tell where each other are, what would you try?".
5. **Decision rules:** no unprompted tap → the still is not inviting enough;
   pop once then stop → one interaction is not enough payoff; trip stalls at
   the cat → the pass-on rule is not legible; someone moves a phone expecting
   the balloon to follow → proximity is the next step.
6. **If position turns out to matter**, build the declared order first
   (laptop shows four slots, players drag the icons into the row). The camera
   version is the one that makes moving a phone actually count, and the one
   worth the half-day once the design is proven.
7. **Parked:** cat hears the pop (the reaction must look different from the
   balloon reaction, or it reads as random), manual pairing, the visitor
   crossing.

## Testing switches

- `?panel=1` … `?panel=4` forces that phone to claim a panel, so one phone
  can be walked through all four. Add it to the URL; it survives the Share
  parameters. Off by default.
- `?debug` prints a grey block at the bottom left: panel, where the balloon
  is, whether this phone holds it, the animation, whether the strips loaded,
  the claimed panels and the phone count. This is how a phone without a
  console gets checked.
- Remember the stale-cache rule: if a screen behaves like an older build,
  reload it before suspecting the code. This has cost two sessions already.

## How to run

`npm run phone` (needs `cloudflared` on the PATH:
`winget install --id Cloudflare.cloudflared`, then a new terminal), or Live
Server on port 5500 for laptop-only checks, or the pushed GitHub Pages site
at `https://algaeplant.github.io/Puzzle-Design/` — which serves only what is
committed, so the working tree and the phone can disagree.

Each phone scans the QR and taps to join; each should show a different panel.
The terminal QR carries the bare address; the QR card inside the page carries
the current URL, including `?panel=` and `?debug`.
