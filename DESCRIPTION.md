# Flappy Bird Game - Code Description

This is a Java implementation of the classic Flappy Bird game using Java Swing for the graphical user interface.

## What the Code Does:

• **Game Window Setup** (`App.java`): Creates a JFrame window with fixed dimensions (360x640 pixels) to display the game

• **Game Engine** (`FlappyBird.java`): Implements the core game mechanics including:
  - Bird character that responds to keyboard input (SPACE or UP arrow)
  - Gravity system that pulls the bird downward
  - Pipe obstacles that move from right to left across the screen
  - Random pipe placement with gaps for the bird to navigate through

• **Game Features**:
  - **Physics**: Bird falls due to gravity and can "flap" upward when space/up key is pressed
  - **Obstacles**: Pipes spawn every 1.5 seconds at random vertical positions
  - **Scoring**: Player earns 0.5 points per pipe passed (1 point per pipe pair)
  - **Collision Detection**: Game ends when bird hits a pipe or falls off the screen
  - **Game Over & Restart**: Press space/up after game over to reset and start a new game

• **Visual Elements**: Renders background image, bird sprite, and pipe sprites using custom PNG images

• **Game Loop**: Runs at 60 FPS using a Timer to update game state and redraw the screen



