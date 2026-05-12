# Space Shooter Game Specification

## Project Overview
- **Project name**: Space Shooter
- **Type**: Browser-based HTML5 canvas game
- **Core functionality**: A vertical space shooter where the player controls a spaceship, shoots enemies, and survives as long as possible
- **Target users**: Casual gamers looking for quick arcade fun

## UI/UX Specification

### Layout Structure
- Full-screen canvas game
- HUD overlay showing score, lives, and wave number
- Start screen with title and "Click to Start" prompt
- Game over screen with final score and restart option

### Visual Design

#### Color Palette
- Background: Deep space black `#0a0a12` with star field
- Player ship: Cyan glow `#00f5ff` with white `#ffffff` accents
- Enemy ships: Magenta `#ff00aa` and orange `#ff6600`
- Bullets (player): Bright cyan `#00ffff`
- Bullets (enemy): Red-orange `#ff3300`
- UI text: White `#ffffff` with cyan accents `#00f5ff`
- Explosions: Yellow `#ffff00` to orange `#ff6600` to red `#ff0000`

#### Typography
- Font: "Orbitron" from Google Fonts (sci-fi style)
- Title: 48px bold
- HUD: 18px
- Game over: 36px

#### Visual Effects
- Starfield parallax background (multiple layers)
- Ship engine glow effect (pulsing)
- Bullet trails with fade
- Explosion particle effects
- Screen shake on player hit

### Components

#### Player Ship
- Triangular spacecraft shape
- Cyan glow outline
- Engine flame animation at bottom
- Smooth keyboard movement (WASD or arrow keys)

#### Enemies
- Various geometric shapes (diamonds, hexagons)
- Different patterns: straight down, diagonal, sine wave
- Pulsing glow effect

#### Bullets
- Small elongated shapes with glow
- Player bullets travel upward
- Enemy bullets travel downward

#### Power-ups (bonus)
- Occasionally drop from destroyed enemies
- Green orb: extra life
- Yellow orb: rapid fire (temporary)

## Functionality Specification

### Core Features
1. **Player Movement**: Arrow keys or WASD to move horizontally and vertically
2. **Shooting**: Spacebar to fire (auto-fire when held)
3. **Enemy Spawning**: Waves of enemies with increasing difficulty
4. **Collision Detection**: Bullets hit ships, ships hit enemies
5. **Scoring**: Points for destroying enemies (10-50 based on type)
6. **Lives**: Start with 3 lives, lose one on collision
7. **Difficulty scaling**: Enemies spawn faster each wave

### User Interactions
- Arrow keys / WASD: Move ship
- Spacebar: Fire bullets
- Click: Start game / Restart after game over

### Game States
1. **Start**: Title screen, waiting for click
2. **Playing**: Active gameplay
3. **Paused**: Press P to pause (optional)
4. **Game Over**: Show final score, click to restart

### Edge Cases
- Player cannot move outside canvas bounds
- Bullets removed when off-screen
- Enemies removed when off-screen (no penalty)
- Maximum 5 player bullets on screen

## Acceptance Criteria
- [x] Game loads without errors
- [x] Player ship responds to keyboard input smoothly
- [x] Bullets fire and travel correctly
- [x] Enemies spawn in waves and move in patterns
- [x] Collision detection works for all object interactions
- [x] Score updates correctly
- [x] Lives decrease on player hit
- [x] Game over triggers when lives reach 0
- [x] Visual effects render (particles, glow, stars)
- [x] Game can be restarted after game over