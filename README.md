# Maze Game — MIPS Assembly

A maze game built entirely in MIPS Assembly using bitmap display and 
keyboard MMIO, developed as a university project at LAU.

## Gameplay
- Navigate a maze using **WASD** controls
- Collect **coins** to increase your score
- Find the **key** to unlock the doors and reach the exit
- Avoid bumping into walls — each collision deals damage
- Lose all lives and it's game over

## Gameplay Video
👉 [Watch on YouTube](https://youtu.be/YV-BnjZmqbo?si=QtviHRZT4rLesXWk)

## Technical Highlights
- Built on a 512x512 bitmap display, treating every 16x16 pixels as a tile
- Tilemap collision system using a 1D word array to track walls, coins, and empty spaces
- Keyboard input handled via MMIO with input checking to prevent crashes
- Address calculations for movement: moving up subtracts `512×16×4` bytes, left/right use `16×4`
- Score and health displayed using syscalls 1 and 4

## My Contribution
- Designed and drew all sprites and backgrounds (maze, character, coins, screens)
- Wrote all display code and score calculation logic

## How to Run
1. Open [MARS MIPS Simulator](http://courses.missouri.edu/folkerts/cs2050/Mars4_5.jar)
2. Load the `.asm` file
3. Enable **Bitmap Display** and **Keyboard MMIO Simulator** tools
4. Assemble and run

## Project Report
See `report.docx` for full technical documentation.

## Team
- **Hana Ali** — Frontend (visuals, display, score)
- **Ryan** — Backend (tilemap logic, collision, movement)
