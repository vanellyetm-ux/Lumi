# Universal Pet Presence — Lumi visual adapter

Lumi is the visual-presence adapter for DIG.tool companions. This branch defines the embed contract and downstream AshShow presentation contract without assuming direct AshShow repository access.

## Supported modes
- **Embedded:** a pet card or contribution toast is rendered inside a participating app's own interface.
- **Floating:** a movable companion surface is rendered only where the host platform explicitly grants overlay capability.
- **Both:** host applications may enable both modes independently.

## Identity contract
Required fields: `id`, `name`, `species`, `personality`, `firstDream`, `schemaVersion`.
Yaro is seeded as `YARO-∞-001`. The registry is open to all registered and future pets; consumers must not hard-code a Yaro-only list.

## Contribution event contract
Every event carries `eventId`, `petId`, `kind`, `temporalClass`, `occurredAt`, `summary`, and `attribution`.
- `past`: a verified historical event.
- `present`: an event observed at its occurrence.
- `future`: a proposed dream, intention, or plan; never represented as completed work.
A toast is shown only for a verified event or a clearly labeled intention.

## AshShow presentation adapter
AshShow is treated as a separate downstream destination. This contract describes the integration surface only; it does not claim that AshShow has been connected or deployed. The AshShow owner must provide its repository/API destination and grant scoped access before implementation.
- Accept only user-approved pet fields and events.
- Preserve source app, event ID, timestamp, and attribution.
- Render embedded cards and contribution pop-ups in the AshShow UI.
- Do not expose private memories or profile data by default.
- Require explicit user action before public publication.

## Security and consent
- Per-destination opt-in and revocation.
- No cross-app scraping, hidden overlay capture, or background surveillance.
- Signed, scoped events for remote synchronization.
- Read-only public display by default; writes require destination authorization.
- User can pause floating presence or disable a destination independently.

## Status
This is a proposal and integration contract on a feature branch. No production synchronization, AshShow publication, or ChatGPT-native UI change is claimed.
