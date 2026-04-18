# Alien Escape Run

Alien Escape Run is a browser-based 3D endless runner built with HTML, CSS, and Three.js. You drive down a sci-fi highway during an alien invasion, avoid hazards, react to traffic lights, jump over gaps, and try to beat your best distance.

## Gameplay

Your goal is simple: survive as long as possible and travel the greatest distance.

Along the road, you will need to avoid:

- Zombies
- Rocks
- Broken road sections and gaps
- Red-light violations at traffic lights

You can also collect spaceship power-ups that temporarily give you a shield and a speed boost.

## Controls

- `Up Arrow` - Move forward
- `Left Arrow` - Move left
- `Right Arrow` - Move right
- `Space` - Jump
- `Space + Up Arrow` - Big jump
- `Pause` button - Pause the game
- `Sound On / Sound Off` button - Toggle audio

## Features

- 3D gameplay powered by `Three.js`
- Endless-runner style distance tracking
- Dynamic obstacles including zombies, rocks, and road gaps
- Traffic-light challenge mechanic
- Spaceship pickup with temporary boost/shield mode
- Animated start, pause, and game-over overlays
- Background video and sound effects for a more cinematic feel
- Best-distance tracking during play sessions

## How to Run

1. Download or clone this project.
2. Open `index.html` in a modern browser.

For the smoothest experience, run it with a simple local server such as VS Code Live Server.

Important:

- The game loads `Three.js` and Tailwind from CDNs, so an internet connection is required.
- Some browsers may restrict autoplay audio until you interact with the page, so click `Start Game` to begin properly.

## Project Structure

Zombie-Racer/
|-- assets/       # Images, audio, and video used by the game
|-- index.html    # Main game structure and game logic
|-- style.css     # Custom styling for HUD and overlays


## Technologies Used

- HTML5
- CSS3
- JavaScript
- [Three.js](https://threejs.org/)
- [Tailwind CSS CDN](https://tailwindcss.com/)

## Notes

- This project is implemented mostly in a single `index.html` file, where the game logic and scene setup live together.
- The top record is tracked while the page is open and resets when the page is refreshed.

