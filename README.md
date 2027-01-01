# Late Clock

**My clock is always late. Now I know why.**

A big wall clock ticks quietly. Somebody turns off the light. Then twelve pairs of eyes open in the dark. The numbers grow legs, jump down to the sideboard, count "5, 6, 7, 8" and dance. Suddenly the light goes on again. Everybody runs back to the clock, and not everybody finds the right place.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 12 characters with eyes, arms, legs and blue shoes
- Every jump, step, kick and spin is calculated. There are no animation files
- 48 rubber arms and legs in one shape, bent new for every picture
- The 6 stands on its head and becomes a 9
- Day, moonlight through a window, and a party with moving lights
- How many mistakes are on the clock at the end?
- No image files, no 3D model files, no video footage

## Technologies

JavaScript, Three.js, WebGL.

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox. A computer with a graphics card runs it smoothly.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Late_Clock.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `clock.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Drag | Turn the camera |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Tick, Night, Party or Light |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

## Project structure

```
Late_Clock/
├── index.html
├── style.css
├── clock.js            the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         camera, lights, clock hands, controls
    ├── story.js        every move of every number
    ├── things.js       numbers, clock, radio, room
    └── finish.js       glow, film colour and grain
```

## Make it yours

- **Other mistakes at the end:** `WRONG` in `src/story.js`
- Who leaves first: `LEAVE`. Who comes back last: `RETURN`
- New dance steps: the function `dance` in `src/story.js`
- Another wall: the colour `#e2371d` in `src/things.js`

## Licence note

`clock.js` contains Three.js (MIT licence) and the font Helvetiker Bold that comes with Three.js (its licence text is inside the font data).
