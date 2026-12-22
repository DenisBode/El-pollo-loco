# El Pollo Loco

A jump-and-run game for the browser, written in object-oriented JavaScript on an HTML canvas. Pepe runs
through the desert, collects coins and bottles and fights his way past the chickens to the final boss.

This is a learning project of the Developer Akademie.

**Live:** https://elpolloloco.denis-bode.de

## Features

- **Gameplay:** Run, jump on chickens, collect coins and bottles and throw bottles at the enemies and
  the final boss.
- **Status display:** Bars for health, coins and bottles, plus counters for lives and bottles.
- **Screens:** Start screen with loading bar, pause screen, game over and win screen with restart.
- **Three languages:** English, German and Spanish, switchable on the start screen.
- **Story and controls:** A story dialog and an info dialog that explains the controls.
- **Sound:** Background music and effects with a mute button.
- **Touch controls:** Buttons for running, jumping and throwing on phones and tablets, with a hint to
  turn the device to landscape.

## Controls

| Key | Action |
| --- | --- |
| Arrow left / right | Run |
| Space | Jump |
| D | Throw a bottle |
| P | Pause |

## Tech stack

- HTML and CSS
- JavaScript with classes (no framework, no build step)
- Canvas 2D
- JSDoc for the code documentation

## Getting started

```bash
git clone https://github.com/DenisBode/El-pollo-loco.git
cd El-pollo-loco
```

Open `index.html` in the browser, or serve the folder locally:

```bash
python -m http.server 5500
```

Then open http://localhost:5500.

## Project structure

```text
classes/       One class per file: character, enemies, collectables, status bars, screens, world
levels/        Level data (level1.js)
js/            Start of the game, key handling, language, timers
styles/        CSS, including the layout for small screens
img/, audio/   Graphics and sounds
fonts/         Local fonts
docs/          Generated JSDoc documentation
index.html     The game
impressum.html Legal notice
```

## Credits

Graphics and sounds are part of the course material of the Developer Akademie.

## Contact

- Portfolio: https://denis-bode.de
- LinkedIn: https://www.linkedin.com/in/denis-sven-bode-981b4223b
- GitHub: https://github.com/DenisBode
