# Claude App Games

[Описание на русском](README.ru.md)

Four games and toys hidden in the Claude desktop app, each running on its own as a single page. Nothing to install, no internet needed.

> **Keep this private.** The code belongs to Anthropic, and both snow scenes are marked early access in the source. Please don't publish or share it.

## Play

Download the repository, open a game's folder and double-click `index.html`. Use a recent Chrome or Edge. The pages follow the browser's language, English or Russian.

## Snow

![A snowman on the message box, next to the greeting "Let it snow"](docs/snow.png)

Snow from the app's home screen. It falls, piles up on the message box, and you can play with it.

- Dig with the mouse, or grab a handful, roll it and throw it.
- Put one ball on another to make a snowman. Its eyes follow the cursor.
- Three balls make a snowman with a scarf. Four fall apart, and so does a head more than 1.2 times wider than the ball under it.
- Pull out the bottom ball and the snowman collapses.
- Leave the mouse alone for five minutes and a storm starts to build. It takes an hour to reach full strength, and calms down when you move the mouse.
- Click the spark by the greeting.

Drifts take minutes to grow, so the page runs through the first three minutes at once. **More snow** skips ten minutes, **Blizzard** skips an hour.

## Code Snow

![A storm drawn in dots, with Clawd standing on the message box](docs/code-snow.png)

The same winter on the Code tab, drawn in dots, with Clawd standing on the message box.

- Snow settles on Clawd's head. He shakes it off now and then, or when you click him.
- With no snow on him, a click makes him take out his laptop.
- The mouse stirs the air and digs the drifts at the bottom of the page.
- After five minutes without the mouse a whiteout sweeps by. **Blizzard** calls it up: press the button and keep the mouse still.

## Clawd Quest

![Clawd in a winter hat and the line "'Twas the night before code freeze"](docs/clawd-quest.png)

A platformer drawn in dots. In the app it waits on the screen that says Claude couldn't load, if Anthropic has turned it on for your account.

| Key | What it does |
|---|---|
| `Space` | Start Ultra Mode, the endless run |
| `Q` | Start a story quest |
| Arrows, `Space` | Move and jump |
| `Enter`, `Esc` | Pause, leave |
| `C` | Show the controls |
| `W`, `V`, `H` | Wave, sit at a computer, have some cocoa (hula in other seasons) |

The stories are Sunrise Sparks, Git Blame, Rubber Duck Lagoon, Scope Creep and Dependency Hell, plus a seasonal one, Code Freeze. From December to February the page turns on winter mode, with a hat, snow and gifts. The engine has this mode, but the app itself never switches it on.

## Flying Clawd

![Clawd coming down on a parachute](docs/flying-clawd.png)

On the Code tab you can pick Clawd up off the message box. Let go and he finds his own way home:

- **parachute** if you lift him high and let go
- **wingsuit** if you throw him sideways from up high
- **jetpack** if you carry him far to the side
- **hop** if you lift him just a little

## More inside the app

The games are a small part of it. The app also holds screen themes with 102 ready-made 3D worlds, mods that change its interface, a Bluetooth desk pet, 3D modelling for printing and plenty of small surprises. [FINDINGS.md](FINDINGS.md) lists them and says what you can do with them.

## What is original

The `original` folders hold the files exactly as the app ships them, and the pages contain the same code. It is edited only at the edges: the export line, and in Flying Clawd the import line too.

| Page | Original | Found in |
|---|---|---|
| Snow | `15549e93…` (`Snow`), with `601c4853…` for balls and snowmen and `94806b61…` for drifts | the app's cache of claude.ai scripts |
| Code Snow | `a8e6a12d…` (`CodeSnow`), with `94806b61…` and the animation `c838f53ee…` | the same cache; the animation is in `ion-dist.asar` |
| Clawd Quest | `clawdQuestEngine-DMhrVJWy.js` and its styles | `app.asar` |
| Flying Clawd | `c3b9c6b9b…` (`dragClawd`) | `ion-dist.asar` |

Ours is the framing: the message box and greeting around the game, the buttons, skipping time, and stand-ins for the few app functions the modules call. The pages send nothing anywhere.

Taken from Claude 20.3155.1.0 for Windows in December 2026.
