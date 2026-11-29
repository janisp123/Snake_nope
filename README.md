# Cube Collector

An early browser-game experiment in JavaScript and Canvas. You steer a yellow cube while the blue cubes flee, swerve and spread out. The challenge was to make a chase interesting with just a few movement rules.

## Play locally

Open `index.html` in a browser. Move with **WASD** or the **arrow keys**. Each catch earns one point. Catch every blue cube before your health runs out to refill the bar. Every 30 seconds the next wave can hold one more cube. Press **Space** after game over to restart.

## How the chase works

Targets steer away from the player and from one another. Sideways movement makes them harder to corner. In [game.js](game.js), the `CFG` block controls speed, health drain and wave growth. The evasion module handles steering.

## Roadmap ideas
- Limit maximum cubes to prevent impossible swarms.
- Add sound effects for catches and game over.
- Power-ups (e.g. speed boost, health pack).
- Scoreboard persistence (local storage).

## License
Do whatever you want with it. Just have fun.
