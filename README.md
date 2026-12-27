# Satisfactory Seed Analyser

A static browser app for Satisfactory 1.2+ randomized resource-node worlds.

- Enter a signed 32-bit world seed and the matching randomization/purity settings.
- Generate predicted resource assignments with a deterministic JavaScript port of the upstream randomizer.
- Click any of the 459 standard resource-node positions and record the resource seen in-game.
- Track matches/mismatches, autosave observations in this browser, and export JSON.

**Important:** This is a deterministic simulator and validator, not a machine-learning model that discovers an unknown seed from a few observations. The seed and settings are inputs; observations validate the prediction.

## Compatibility
The coordinate dataset is sourced from rockfactory/satisfactory-logistics and is described as a presumed 1.2.3.1 snapshot. It is not independently verified against every later 1.2.x build. Resource wells, fracking satellites and geysers are not currently included in the clickable 459-node list. The randomizer is ported from the MIT implementation by Konsl; verify against the upstream tool after game patches.

## Tests
With Node.js 22+, run `npm test`. GitHub Actions runs tests before deployment.

## GitHub Pages
If Pages is not already enabled, select **Settings → Pages → Build and deployment → GitHub Actions**. The workflow deploys the repository root after tests pass.

See THIRD_PARTY_NOTICES.md for attribution. Independent community project; not affiliated with Coffee Stain Studios.
