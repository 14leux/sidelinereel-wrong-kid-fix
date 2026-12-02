# SidelineReel Wrong-Kid Fix (prototype)

A small clickable prototype of one flow from a product spec for SidelineReel, an app that cuts youth sports game footage into a personal highlight reel for each kid.

**The problem:** when two jersey numbers look alike (4 and 14, 1 and 11, 12 and 21), a clip can land in the wrong kid's reel.

**The fix shown here:** unsure clips are held out of every reel, the coach confirms who it is, and a parent can report a wrong clip with one tap.

**Live link:** https://sidelinereel-wrong-kid-fix.vercel.app

> Everything here is **sample data**. The club, players, clips and numbers are made up, the "footage" is drawn graphics, and nothing is saved. There is no backend, login or database. It is a demonstration, not a product.

## The flow

A step strip at the top shows where you are: **1 Confirm clips, 2 See the parent's reel, 3 Send the recap.**

1. **Welcome.** A short card explains the situation. Tap Start.
2. **Coach view.** Held clips come up one at a time ("Clip 1 of 5"). The jersey in the clip has the unclear digit blurred, and a warning shows which numbers on the roster look alike. The two most likely players appear as large buttons with a small jersey, a bar and the words "Likely" or "Unsure". Tap one to confirm. The clip slides away, the next one comes in, that player's reel count pulses and the "kept out of the wrong reel" tally counts up. A "Not sure?" link opens a picker for any other player, optional reason chips and a discard button. When the queue is empty, an "All clear, the recap is ready" message leads to the parent view.
3. **Parent view.** Shown as a phone screen with one kid's reel. Every clip has a large "Not my kid" button, which removes the clip at once and sends it back to the coach. The recap panel shows the send time, the number of clips and zero wrong clips. "Skip to 18:00" (next to the step strip) sends the recap on time and leaves out any clips the coach never confirmed.

The background is a slowly moving chalk tactics board. Animations switch off for people who prefer reduced motion.

## How it maps to the spec

| Spec behaviour | Where to see it |
|---|---|
| Clip with look-alike numbers is held, shows both candidate names, and is in no reel | Coach view, the clip card and its two player buttons |
| Coach confirms a name and the clip appears only in that player's reel | Tap a player, then open Parent view |
| Reason for the correction is optional | "Not sure?" panel; confirming works without a reason |
| Parent taps "Not my kid" and the clip leaves the reel at once and returns to the queue | Parent view |
| Weekly recap sends on time without unconfirmed clips and says how many were left out | "Skip to 18:00" next to the step strip; the coach side then shows the sent recap and the held-back clips |
| Reel cover only ever uses a confirmed clip | Parent view, "Reel cover" |

## Run it

It is one static file. Open `index.html` in a browser, or deploy the folder to any static host. No build step.

Reference: https://ajaia.ai
