# Clickbait

**The game you always wanted to play.** An endless crowd runner you play in the browser. Start with five little blue stick figures, pick the gate that leaves you with more, and shoot the reds so they join you. Pick wrong and part of your own army turns red and charges.

**[Play it here](https://masterdream151.github.io/clickbait/)**. It works on phones and computers, with nothing to install and no account.

![Clickbait gameplay](images/gameplay.png)

## How to play

- **Steer:** drag anywhere, or use the left and right arrow keys or A and D.
- **Gates:** both sides are close. Work out which one leaves you with the bigger army. Three right in a row brings reinforcements.
- **Wrong gate:** 30% of your army turns red, runs ahead and attacks.
- **Guns:** steer over a glowing gun to pick it up. You keep it for 15 seconds, then you are back to pistols.
- **Distance:** a marker arch and a new world every 300 m. Percent gates start after 2,000 m.
- **Sound:** tap the speaker, or press M.

Your farthest run and biggest army are saved in your own browser.

## Files

- `index.html` is the whole game: drawing, sound, rules and menus.
- `lib/` holds the libraries (React, htm, Tailwind CSS) and fonts it uses, with their licenses, so it loads nothing from other sites.
- `images/` has the icon and preview picture.

There is no build step, and GitHub Pages serves the files as they are. To run it on your own computer, download the repo and open `index.html`.

## Tuning

The numbers that set the feel are near the top of the script in `index.html`: `CAP` (most figures drawn), `GUN_TIME`, `GUNS`, `START`, `FAR`, `speedAt` and the `T` line (how tough the reds are, how many turn on a wrong gate, and so on).
