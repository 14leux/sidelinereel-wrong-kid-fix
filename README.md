# SidelineReel Wrong-Kid Fix (prototype)

A small clickable prototype of one flow from a product spec for SidelineReel, an app that cuts youth sports game footage into a personal highlight reel for each kid.

**The problem:** when two jersey numbers look alike (4 and 14, 1 and 11, 12 and 21), a clip can land in the wrong kid's reel.

**The fix shown here:** unsure clips are held out of every reel, the coach confirms who it is, and a parent can report a wrong clip with one tap.

**Live link:** https://sidelinereel-wrong-kid-fix.vercel.app

> Everything here is **sample data**. The club, players, clips and numbers are made up, the "footage" is drawn graphics, and nothing is saved. There is no backend, login or database. It is a demonstration, not a product.

## How it maps to the spec

| Spec behaviour | Where to see it |
|---|---|
| Clip with look-alike numbers is held, shows both candidate names, and is in no reel | Coach tab, "Needs a look" |
| Coach confirms a name and the clip appears only in that player's reel | Tap a name, then check Parent reel |
| Reason for the correction is optional | Reason chips on each card; confirming works without one |
| Parent taps "Not my kid" and the clip leaves the reel at once and returns to the queue | Parent reel tab |
| Weekly recap sends on time without unconfirmed clips and says how many were left out | "Simulate the deadline passing" in the recap panel |
| Reel cover only ever uses a confirmed clip | Parent reel tab, "Reel cover" |

## Run it

It is one static file. Open `index.html` in a browser, or deploy the folder to any static host. No build step.

Reference: https://ajaia.ai
