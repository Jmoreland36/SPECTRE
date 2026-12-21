# SPECTRE Command Center

**ONE COMMAND. COMPLETE CONTROL.**

SPECTRE is an Elite Dangerous companion project with a cinematic Command Deck identity: black, crimson red and bone white.

## Project status

The GitHub repository has been created and the release automation foundation is being prepared. The application source package has **not yet been committed** to this repository. This repository is not a downloadable application release yet.

The intended application areas are:

- Command Deck and live commander status
- Exploration and exobiology archive
- Fleet and ship loadout workspace
- Engineering and progression tracking
- Flight log and journal archive
- Integrations for EDDI, EDMC, EDDiscovery and EDCoPilot
- Shipyard import/export workflows for Coriolis and EDShipyard

## Local data and privacy

SPECTRE's local commander archive and settings are intended to remain on the user's machine under:

`%APPDATA%\SPECTRE Command Center`

Do not commit journal files, commander archives, webhook URLs, API tokens, credentials, or personal configuration.

## Releases

Public releases will be published through GitHub Releases after the source package and release checks are in place. The Boxing Day 2026 workflow is scheduled for 00:00 UTC (UK time is GMT on 26 December). GitHub scheduled jobs can start late; this is not a guarantee of execution at the exact second.

The scheduled workflow is fail-safe: it will not publish anything unless a validated release ZIP has been added at the expected path.

## Current limitations

- The application source code and tested release ZIP are not yet present in this repository.
- No release should be considered published until a GitHub Release appears under the Releases page.
- Third-party live integrations and ship-stat calculations must be validated before being advertised as operational.
