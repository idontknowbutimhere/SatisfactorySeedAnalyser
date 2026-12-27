# Satisfactory Seed Analyser

A static browser app for Satisfactory 1.2+ randomized resource-node worlds.

- Enter a signed 32-bit world seed and the matching randomization/purity settings.
- Generate predicted resource assignments using a JavaScript port of the deterministic randomizer.
- Explore the world on a terrain underlay with pan/zoom, coordinate grid and searchable resource markers.
- Click any of the 459 standard resource-node positions and record the resource seen in-game.
- Track matches/mismatches, autosave observations in this browser, and export JSON.

**Important:** This is a deterministic simulator and validator, not a machine-learning model that discovers an unknown seed from a few observations. The seed and settings are inputs; observations validate the prediction. Always verify predictions against your game, especially after game patches.

## Compatibility and data

The coordinate dataset is sourced from rockfactory/satisfactory-logistics and is described as a presumed 1.2.3.1 snapshot. It is not independently verified against every later 1.2.x build. Resource wells, fracking satellites and geysers are not currently included in the clickable 459-node list.

The randomization engine is ported from Konsl/satisfactory-world-generator and follows its deterministic random stream, sorting, distribution and purity rules. Cross-check it against the upstream reference tool after game updates.

The terrain underlay is rendered by FICSIT Atlas and credited in the app. The map coordinate plane uses the game's world coordinates in centimetres, with the map extent represented as ±400,000 cm on both axes.

## Tests

With Node.js 22+, run npm test. GitHub Actions runs tests before deployment.

## GitHub Pages

Select Settings → Pages → Build and deployment → GitHub Actions if Pages is not already enabled. The workflow deploys the repository root after tests pass.

Independent community project; not affiliated with Coffee Stain Studios. See THIRD_PARTY_NOTICES.md for attribution.