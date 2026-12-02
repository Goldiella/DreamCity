# DreamCity

DreamCity is an early browser-based 3D life-simulation prototype built with Three.js.

## Run it
Open the repository's GitHub Pages site after deployment. The game needs an internet connection because Three.js and the character GLB files are loaded from their public CDNs.

## Current prototype
- 3D city environment with roads, buildings, a park and waterfront.
- Seven selectable rigged adult character models.
- Four additional animated adult residents placed around the city.
- Idle, walk and run animation controls where supplied by the model.
- Keyboard movement (WASD / arrows), Shift to run, mouse orbit and zoom.
- Day / sunset lighting toggle.

## Character asset credits
The included character models are provided by **vinish.dev** under **Creative Commons Attribution 4.0 (CC BY 4.0)**. The game loads the models from the creator's public model host rather than copying the raw model files into this repository.

Credit: "3D people models by vinish.dev (https://vinish.dev/free-3d-models/people), CC BY 4.0."

Model collection details and license: https://vinish.dev/free-3d-models/people

## Important status
This is an early playable prototype, not the complete DreamCity design. It does not yet include online multiplayer, player accounts, chat, family destiny, houses/interiors, jobs, banking, shopping, cars, or a full avatar creator. The current supplied model collection contains adult characters only; child models and age-specific avatar options are not included yet. Those systems need separate implementation and testing.

## Technology
- Three.js
- GLTFLoader
- OrbitControls
- GitHub Pages
