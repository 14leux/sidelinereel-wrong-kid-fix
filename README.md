# SidelineReel Wrong-Kid Fix (prototype)

A clickable prototype of one flow from a product spec for SidelineReel, an app that cuts youth sports footage into a personal highlight reel for each kid.

**The problem:** on camera, shirt numbers like 4 and 14, 1 and 11, or 12 and 21 can look the same, so a clip can land in the wrong child's reel.

**The fix shown here:** clips the camera isn't sure about are held out of every reel until the coach says who is in them. Parents can report a wrong clip with one tap. The Sunday recap still goes out on time, without anything unconfirmed.

**Live link:** https://sidelinereel-wrong-kid-fix.vercel.app

> Everything here is **sample data**. The club (Riverside Rockets, Under-12s), players, games and clips are made up, the "footage" is drawn in SVG, and nothing is saved. There is no backend, login or database. It is a demonstration, not a product.

## The flow

A three-step strip runs along the top: **1 Confirm the held clips, 2 Check what parents see, 3 Send Sunday's recap.** Beside it, a demo clock button ("Skip to 18:00") jumps to the Sunday deadline. After the deadline it becomes "Start over".

1. **Opening screen.** A camera viewfinder shows a player from behind with mud over the first digit of his shirt, so it reads "?4". Two notes spell out the stakes: "14, Kofi Mensah, if there's a 1" and "4, Jabu Dlamini, if there isn't".
2. **Coach view.** Held clips come up one at a time ("Clip 1 of 5"), drawn as broadcast frames with a score bar and a caption explaining the doubt. Each held clip has its own physical cause: mud, an arm across the digit, motion blur, or a fold in the shirt. Games are shot by day, at dusk or under floodlights.
   - The two most likely players appear as large buttons, each showing a bar, the word "Likely" or "Unsure", and the evidence ("Read as 14 in 3 of 5 frames"). Keys 1 and 2 also work.
   - Confirming sends the clip flying to that player's reel and plays an orange pass on the background board. The "Saved from the wrong reel" counter ticks up.
   - "Not sure?" opens a picker for anyone else on the roster, optional reasons, and a discard option.
   - Below the clip, a team sheet lists each player's clip count. Brackets join the number pairs the camera mixes up.
3. **Parent view.** A phone shows one child's reel: a cover clip (only ever a confirmed one), the week's clips, and a "Not my kid" button on each. Tapping it removes the clip at once and sends it back to the coach. A switcher changes which child's family you are viewing.
4. **Sunday 18:00.** The coach side shows the message every family received: a chat bubble with a strip of that child's clips. Below it is the list of families it went to, and a greyed "bench" of held-back clips nobody confirmed. The phone's recap card shows the send time, the clip count, zero wrong clips and how many were left out.

On desktop the coach view and the phone sit side by side. On a phone they switch with "Coach view" and "Parent view" tabs.

The background is a slowly moving chalk tactics board, with O and X markers and the occasional arrowed pass. It fades behind the content, pauses when the tab is hidden, and stays still for anyone who prefers reduced motion.

## How it maps to the spec

| Spec behaviour | Where to see it |
|---|---|
| Clip with look-alike numbers is held, shows both candidate names, and is in no reel | Coach view, the held clip and its two player buttons |
| Coach confirms a name and the clip appears only in that player's reel | Tap a player, then look at the phone (or the Parent view tab) |
| Reason for the correction is optional | "Not sure?" panel; confirming works without a reason |
| Parent taps "Not my kid" and the clip leaves the reel at once and returns to the queue | Parent view, any clip |
| Weekly recap sends on time without unconfirmed clips and says how many were left out | "Skip to 18:00"; the coach side then shows the message sent and the held-back bench |
| Reel cover only ever uses a confirmed clip | Parent view, "Reel cover" |

## Run it

It is one static file. Open `index.html` in a browser, or deploy the folder to any static host. There is no build step. Fonts load from Google Fonts. Everything else is inline.

Reference: https://ajaia.ai
