# 👻 Shadow Chase

Collect golden gems in a neon city and dodge ghosts that retrace your steps. Every 10 seconds of game time, a new shadow starts at your original spawn point and follows the route you took from the beginning of the run.

[Play Shadow Chase online](https://priyankninama.github.io/shadow-chase/) or download and open [index.html](./index.html) in your browser.

## How to play

- Collect golden gems within two game seconds of one another to build a **1× to 5× combo**. Gems earn 10, 20, 30, 40, then 50 points each.
- Watch the countdown. A pink ring marks where the next shadow will appear.
- Grab a cyan clock to slow the shadows for five seconds while you keep moving at full speed.
- Start with **three lives**. A hit costs one life and resets your combo. A dashed ring gives you two game seconds to escape before another hit can count.
- Collect a **blue shield** to absorb one hit without losing a life or breaking your combo.

## Between runs

- **Skins** — Unlock Solar, Lilac and Lime by collecting 15, 40 and 80 gems across runs.
- **Arena** — Choose Neon City, Lagoon or Afterglow.
- **Missions** — Track gems, combos, shield blocks and survival time.
- **Scores** — See your five highest-scoring finished runs, with survival times and peak combos.

**Tip:** Leave the center clear as the countdown approaches zero. A shadow always starts there, even if you’ve moved to the other side of the arena.

## Controls

| Action | Keyboard | Mouse or touch |
| --- | --- | --- |
| Move | WASD or arrow keys | Hold and drag in the arena |
| Pause | Space, P, or Esc | Select the pause button |
| Resume | Space, P, or Esc | Select Resume |
| Toggle sound | M | Select the speaker button |
| Start or retry | Enter or Space | Select Play Now or Play Again |

## Run locally

Download `index.html` and open it in a modern browser. The game runs offline with no installation, build step, or external assets. Music starts when you begin a run.

Your best score, top five runs, mission progress, appearance and sound preferences are saved in the current browser when local storage is available. Scores do not sync across devices.

## Publish with GitHub Pages

1. Create a public GitHub repository named `shadow-chase`.
2. Upload `index.html` and `README.md` directly to the root of the `main` branch and commit the files.
3. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**.
4. Select **main** and **/ (root)**, then click **Save**.
5. Once deployment finishes, open **Settings → Pages → Visit site**. Copy the published URL into the repository’s **About → Website** field so visitors can launch the game.

[GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

## Built with

HTML Canvas draws the pixel art and arena. JavaScript records your position 60 times per game second and replays that history for each shadow. The Web Audio API synthesizes the soundtrack, gem chimes, and other effects in the browser.

## Music credit

The looping chiptune adapts the opening theme of Edvard Grieg’s *In the Hall of the Mountain King*, the fourth movement of *Peer Gynt Suite No. 1*, Op. 46. The source is the public-domain [1888 Edition Peters score](https://imslp.org/wiki/Peer_Gynt_Suite_No.1,_Op.46_(Grieg,_Edvard)). The game uses no third-party recordings.
