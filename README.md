# DreamCity

DreamCity is a browser-based 3D life-simulation prototype built with Three.js.

## Open the game
After the GitHub Pages deployment finishes, visit: https://goldiella.github.io/DreamCity/

The game needs an internet connection because Three.js and the rigged character models are loaded from public CDNs.

## Playable features in this build
- 3D city environment with roads, buildings, a park, pond and waterfront.
- Seven selectable rigged 3D character models and animated city residents.
- WASD / arrow movement, Shift to run, mouse orbit and zoom.
- Avatar profile studio with name, skin-tone preference, hairstyle preference and outfit preference saved in the current browser.
- One-time family destiny wheel with four possible family backgrounds.
- Starter apartment interior with a return-to-city option.
- Six starter careers and repeatable work shifts that add game currency.
- Local wallet and savings transfers using fictional game currency.
- Boutique purchases and a locally saved collection.
- A simple starter car that can be driven with WASD / arrow keys.
- Local city noticeboard for testing message UI.
- Day / sunset lighting toggle.

## Save data and limitations
Progress is stored in the browser's local storage on the device where the game is played. Clearing browser data or switching devices may reset this prototype save.

The city noticeboard is local-only. It is **not** online multiplayer. Real multiplayer requires a secure online server, player accounts, synchronized game state, and moderation/reporting tools. The current build does not yet include real player-to-player chat, live traffic, complete house ownership/rent systems, detailed wearable 3D clothing, or a full mobile-ready account system. Avatar hairstyle and outfit choices are currently saved as profile preferences and do not yet change the supplied model's geometry or clothing.

All balances and purchases are fictional game data; they are not real money or banking services.

## Character asset credits
The included character models are provided by **vinish.dev** under **Creative Commons Attribution 4.0 (CC BY 4.0)**.

Credit: "3D people models by vinish.dev (https://vinish.dev/free-3d-models/people), CC BY 4.0."

## Technology
- Three.js
- GLTFLoader
- OrbitControls
- GitHub Pages
