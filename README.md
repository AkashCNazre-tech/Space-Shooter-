# Space Shooter Game 🚀

A classic arcade-style space shooter game built with Pygame where you control a spaceship, shoot enemies, and dodge asteroids!

## 📸 Screenshot

![Space Shooter Game Screenshot](screenshot.png)

*Gameplay showing the player ship (blue/white triangle), enemies (red rectangles), asteroids (gray circles), and bullets (yellow)*

## 🎮 Game Features

- **Player-controlled spaceship** with smooth movement
- **Enemy ships** that continuously spawn and attack
- **Asteroids** of varying sizes to dodge
- **Shooting mechanics** with bullet projectiles
- **Health system** - survive as long as you can!
- **Score tracking** - earn points by destroying enemies
- **Game over and restart** functionality

## 📋 Requirements

- Python 3.14 (or any Python 3.x version)
- Pygame CE (Community Edition)

## 🔧 Installation

1. **Install Python** (if not already installed)
   - Download from [python.org](https://www.python.org/downloads/)

2. **Install Pygame CE**
   ```bash
   python -m pip install pygame-ce
   ```
   
   > **Note**: If you're using Python 3.14, you need `pygame-ce` instead of regular `pygame` due to compatibility issues.

## 🚀 How to Run

1. Navigate to the game directory:
   ```bash
   cd c:\Users\USER\Desktop\game
   ```

2. Run the game:
   ```bash
   python game.py
   ```

## 🎯 How to Play

### Controls

- **Arrow Keys** (←→↑↓): Move your spaceship
  - `LEFT/RIGHT`: Move horizontally
  - `UP/DOWN`: Move vertically (limited to bottom half of screen)
- **SPACEBAR**: Shoot bullets
- **R**: Restart game (when game over)

### Gameplay

1. **Objective**: Survive as long as possible and rack up a high score!

2. **Scoring**:
   - Destroy enemies: **+10 points** each

3. **Health System**:
   - Starting health: **100**
   - Collision with enemy: **-20 health**
   - Collision with asteroid: **-15 health**
   - Game over when health reaches **0**

4. **Enemies**:
   - Red rectangular ships that fall from the top
   - 5 enemies spawn at game start
   - New enemies spawn when destroyed

5. **Asteroids**:
   - Gray circular objects of varying sizes
   - 8 asteroids spawn at game start
   - Respawn after leaving the screen or being destroyed

## 🎨 Game Elements

| Element | Color | Description |
|---------|-------|-------------|
| Player Ship | Blue/White | Triangle-shaped spaceship you control |
| Bullets | Yellow | Projectiles fired by your ship |
| Enemies | Red | Enemy ships falling from above |
| Asteroids | Gray | Circular obstacles to dodge |
| Background | Black | Space environment |

## 📊 HUD (Heads-Up Display)

- **Score**: Displayed in top-left corner (white text)
- **Health**: Displayed below score
  - Green text when health > 50
  - Red text when health ≤ 50

## 🔄 Game States

### Playing
- Control your ship, shoot enemies, dodge obstacles
- Health and score are actively tracked

### Game Over
- Triggered when health reaches 0
- "GAME OVER!" message displayed
- Press **R** to restart and try again

## 🛠️ Technical Details

### Game Specifications
- **Resolution**: 800x600 pixels
- **Frame Rate**: 60 FPS
- **Shooting Delay**: 15 frames between shots (~0.25 seconds)

### Classes
- `Player`: Your controllable spaceship
- `Bullet`: Projectiles fired by the player
- `Enemy`: Enemy ships that spawn from the top
- `Asteroid`: Obstacles that fall from above

### Collision Detection
- Bullet-Enemy: Destroys both, awards points
- Player-Enemy: Damages player, destroys enemy
- Player-Asteroid: Damages player, destroys asteroid

## 🐛 Troubleshooting

### "ModuleNotFoundError: No module named 'pygame'"
- Install pygame-ce: `python -m pip install pygame-ce`

### Game window doesn't open
- Ensure you have a display/monitor connected
- Check that Python is properly installed

### Game runs too fast/slow
- The game is locked at 60 FPS, but performance may vary based on your system

## 🎓 Tips for High Scores

1. **Stay mobile**: Keep moving to dodge asteroids and enemies
2. **Shoot constantly**: Eliminate enemies before they reach you
3. **Prioritize enemies**: They're worth points and reduce threats
4. **Watch your health**: Green health means you're safe, red means danger!
5. **Use the full movement area**: Don't stay in one spot

## 📝 License

This is a simple educational game project. Feel free to modify and enhance it!

## 🤝 Contributing

Want to improve the game? Here are some ideas:
- Add power-ups (shields, rapid fire, etc.)
- Implement different enemy types
- Add sound effects and music
- Create multiple levels with increasing difficulty
- Add a high score leaderboard

---

**Enjoy the game and aim for a high score! 🎮🚀**
