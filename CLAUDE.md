# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Bee Field** - A bee-themed Xonix-style arcade game where you're a farmer trying to claim a grassy field while avoiding bees that will sting you! Written entirely in vanilla HTML/CSS/JavaScript with no external dependencies.

## Development

**No build process required.** Open `xonix.html` directly in a browser to run the game.

## Architecture

The game is a single HTML file (~1100 lines) containing:

- **Embedded CSS** (~330 lines): Warm pastoral theme with sky background, wooden UI frame, honey-colored progress bar, floating clouds, and nature-inspired animations
- **JavaScript game engine** (~730 lines): Complete game logic using Canvas API

### Core Systems

1. **Grid System**: 150x100 cell grid (600x400 pixel canvas, 4px cells) with cell states: EMPTY (grass), FILLED (claimed grass), TRAIL (dirt path), BORDER (wooden fence)

2. **Game Loop**: 60 FPS using requestAnimationFrame, player updates run 2x per frame for smoother movement

3. **Flood Fill Algorithm**: Iterative implementation for detecting and filling enclosed regions when player completes a trail

4. **Bee Physics**: Bees bounce with velocity-based movement, rotate to face their direction, and have animated flapping wings

5. **Collision Detection**: Checks bee vs trail (player gets stung) and bee vs player position

6. **Decorative Elements**: Random flowers scattered across the field that sway in the breeze

### Game Constants

- Win condition: 75% of playable area filled
- Lives: 3 (displayed as honey jars)
- Bee count: increases by 1 per level
- Score bonus: 1000 × level on level completion

### Color Scheme

```
EMPTY: '#5A8F3E' (grass)      FILLED: '#7CB342' (claimed grass)
TRAIL: '#8B5A2B' (dirt path)  BORDER: '#6B4423' (wooden fence)
Player: Farmer with hat       Enemy: Animated bee with stripes/wings/stinger
```

### Visual Features

- Sky-to-grass gradient background with floating clouds
- Wooden frame UI with cream-colored stat boxes
- Honey jar life indicators
- Golden honey-colored progress bar
- Swaying flower decorations
- "Stung" visual effect when hit by a bee
- Animated bee title decoration
