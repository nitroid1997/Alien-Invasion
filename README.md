# Alien Invasion

A classic 2D space-shooter game built with Python and [Pygame](https://www.pygame.org/). Defend Earth by piloting your ship, shooting down waves of descending aliens, and chasing high scores as the difficulty ramps up with every fleet you destroy.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Gameplay

- A fleet of aliens fills the sky and marches across the screen, dropping down each time it hits an edge.
- You control a rocket ship at the bottom of the screen and fire bullets upward to destroy the aliens.
- Each time you clear a fleet, a **new, faster fleet** spawns and the point value per alien increases.
- You start with **3 lives** (ships). Lose a life when an alien collides with your ship or reaches the bottom of the screen. Lose all lives and the game is over.
- The HUD displays your **current score**, **high score**, **current level**, and **remaining lives**.

## Controls

| Key | Action |
|---|---|
| `Arrow Left` / `Arrow Right` | Move ship left / right |
| `Space` | Fire bullet (max 4 on screen) |
| `Q` | Quit the game |
| **Mouse click** on **Play** button | Start / restart the game |

## Screenshots

> *The game window with the alien fleet, player ship, and scoreboard HUD.*

## Project Structure

```
Alien-Invasion/
├── alien_invasion.py    # Entry point – initializes Pygame, creates game objects, runs the main loop
├── settings.py          # Stores all configurable game settings (screen size, speeds, scoring, etc.)
├── ship.py              # Ship sprite – movement, drawing, and centering logic
├── alien.py             # Alien sprite – movement, edge detection
├── bullet.py            # Bullet sprite – creation, movement, drawing
├── game_function.py     # Core game logic – event handling, collisions, fleet management, level-ups
├── game_stats.py        # Tracks in-game statistics (score, level, lives, high score)
├── scoreboard.py        # Renders the HUD (score, high score, level, remaining ships)
├── button.py            # Draws the "Play" button on the title screen
├── Resources/
│   └── Images/
│       ├── Aliens/      # Alien sprite sheet
│       ├── Ships/       # Player rocket sprite
│       └── Extras/      # Background image, alternate ship model
├── .gitignore
├── LICENSE              # MIT License
└── README.md
```

## Module Overview

| Module | Responsibility |
|---|---|
| `alien_invasion.py` | Application entry point. Sets up the Pygame window, instantiates settings, game objects, and sprite groups, then runs the main game loop. |
| `settings.py` | Central configuration class (`Settings`). Holds static defaults and dynamic values (speeds, scoring multipliers) that scale with each level via `increase_speed()`. |
| `ship.py` | `Ship` sprite. Loads the rocket image, handles continuous left/right movement with boundary checks, and re-centers after a life is lost. |
| `alien.py` | `Alien` sprite. Loads the alien image, moves horizontally based on fleet direction, and reports when it hits a screen edge. |
| `bullet.py` | `Bullet` sprite. Creates a small colored rectangle at the ship's position and moves it upward each frame. |
| `game_function.py` | All game-logic functions: input handling, bullet–alien collision detection, fleet creation/layout, alien movement updates, ship-hit responses, level progression, and screen rendering. |
| `game_stats.py` | `GameStats` class. Tracks lives remaining, current score, high score, and level. Provides `reset_stats()` for new-game initialization. |
| `scoreboard.py` | `Scoreboard` class. Renders score, high score, level number, and remaining-life ship icons onto the screen. |
| `button.py` | `Button` class. Draws a green "Play" button centered on the screen when the game is inactive. |

## Prerequisites

- **Python 3.x**
- **Pygame 2.x**

## Installation & Running

```bash
# Clone the repository
git clone https://github.com/nitroid1997/Alien-Invasion.git
cd Alien-Invasion

# (Optional) Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows

# Install Pygame
pip install pygame

# Run the game
python alien_invasion.py
```

## Configuration

All game settings live in `settings.py`. Tweak any of these to customize gameplay:

| Setting | Default | Description |
|---|---|---|
| `screen_width` / `screen_height` | 1200 x 800 | Window dimensions (fullscreen values commented out) |
| `ship_speed_factor` | 1.5 | Ship movement speed |
| `bullet_speed_factor` | 3 | Bullet travel speed |
| `bullets_allowed` | 4 | Max bullets on screen at once |
| `alien_speed_factor` | 1 | Base alien movement speed |
| `fleet_drop_speed` | 8 | Pixels aliens drop when hitting an edge |
| `speedup_scale` | 1.1 | Multiplier applied to speeds each level |
| `score_scale` | 1.5 | Multiplier applied to alien point values each level |
| `ship_limit` | 2 | Extra lives (total lives = ship_limit + 1) |
| `reduce_alien_rows` | 3 | Rows subtracted from the max fleet height |
| `ship_selector` | 1 | Ship model (1 = rocket, 2 = alternate ship) |

## How It Works

1. **Initialization** – `alien_invasion.py` calls `pygame.init()`, creates the display window, and builds the initial alien fleet.
2. **Main Loop** – Each frame:
   - **Event handling** – Keyboard and mouse events are polled. Arrow keys set movement flags; spacebar fires bullets; clicking "Play" starts or restarts the game.
   - **Update** – The ship, bullets, and aliens update their positions. Off-screen bullets are removed.
   - **Collision detection** – Bullet–alien collisions destroy both sprites and award points. Alien–ship or alien–bottom collisions cost a life.
   - **Level-up** – When all aliens are destroyed, speeds increase, the alien point value grows, and a new fleet spawns.
   - **Render** – The background, ship, aliens, bullets, and HUD are redrawn and the display is flipped.
3. **Game Over** – When all lives are lost, the game deactivates, the mouse cursor reappears, and the "Play" button is shown again.

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

## Author

**Rudra Palande** – [rudrap199727@gmail.com](mailto:rudrap199727@gmail.com)
