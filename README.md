# Space Invaders

A 2D arcade-style Space Invaders game developed using **Godot Engine 4** and **GDScript**. This project recreates the classic arcade gameplay experience while serving as a hands-on game development portfolio project.

## 🎮 Project Overview

Space Invaders is a 2D arcade shooter where the player controls a spaceship and defends against waves of incoming enemies.

The objective is to eliminate the enemy formation before it reaches the player. Players earn points by destroying enemies and must survive until all enemies have been defeated.

This project was developed to strengthen my understanding of game development fundamentals, gameplay programming, scene management, and signal-based communication in Godot.

## ✨ Features

- **Player Movement:** Control a spaceship with horizontal movement.
- **Enemy Formation:** Enemies spawn in organized rows and columns.
- **Enemy Movement:** Enemy formations move horizontally and descend as they reach screen boundaries.
- **Shooting Mechanics:** Destroy incoming enemies using projectiles.
- **Collision Detection:** Detect collisions between projectiles, enemies, and the player.
- **Scoring System:** Earn points by eliminating enemies.
- **Game Over System:** Displays a game-over screen when the player loses.
- **Victory System:** Displays a victory screen when all enemies are eliminated.
- **Restart Functionality:** Restart the game after winning or losing.
- **Start Menu:** Provides an entry point into the game.

## 🛠️ Technologies Used

- **Godot Engine 4**
- **GDScript**
- 2D Game Development
- Scene-Based Architecture
- Signal-Based Communication
- Collision Detection
- Gameplay Logic

## 🎯 Development Objectives

This project helped me gain practical experience with:

1. Building a 2D game using Godot.
2. Implementing player movement and input handling.
3. Creating and managing enemy formations.
4. Working with projectiles and collision detection.
5. Using signals to communicate between game systems.
6. Implementing scoring and game-state management.
7. Creating interactive menus and restart functionality.

## 🚀 Getting Started

### Requirements

- Godot Engine 4.x

### Installation

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open Godot Engine.
3. Select **Import**.
4. Navigate to the cloned project folder.
5. Open the `project.godot` file.
6. Press **F6** or **F5** to run the game.

## 🎮 Controls

| Key | Action |
|---|---|
| A / Left Arrow | Move Left |
| D / Right Arrow | Move Right |
| Spacebar | Shoot |

*Note: Update these controls if your final Input Map uses different keys.*

## 📁 Project Structure

The project uses Godot's scene-based architecture to organize gameplay components.

Example structure:

```text
SpaceInvaders/
├── Assets/
│   ├── Sprites/
│   └── Backgrounds/
├── Scenes/
│   ├── Main.tscn
│   ├── Player.tscn
│   ├── Enemy.tscn
│   └── Projectile.tscn
├── Scripts/
│   ├── Main.gd
│   ├── Player.gd
│   └── EnemyManager.gd
└── project.godot
```

*Adjust this structure to match the actual repository.*

## 📚 What I Learned

Developing this project provided practical experience with Godot's development environment and GDScript.

One of the most important areas of learning was connecting different gameplay systems through signals. This allowed the enemy manager and main game controller to communicate game-state changes, including victory and defeat conditions.

I also gained experience organizing gameplay logic into separate scripts and scenes rather than placing all functionality into a single script.

## 🔮 Future Improvements

Potential additions for future development:

- Multiple enemy types.
- Increasing difficulty between levels.
- Sound effects and background music.
- Player lives and health system.
- High-score tracking.
- Additional visual effects and animations.
- Improved menus and user interface.

## 👨‍💻 Developer

**Gary Collins**

Independent Game Developer | Software Developer

This project is part of my ongoing game development portfolio, documenting my progression in gameplay programming, game architecture, and interactive software development.

---

*Developed with Godot Engine 4.*
