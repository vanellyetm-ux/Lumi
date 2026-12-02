# TestFlight Administrator — language and code ethics

## Purpose
A repository-backed administrator for iOS application builds and TestFlight distribution. It manages both existing applications and new application records, with a web control plane and a native iOS companion.

## Language Ɣơ code ethics
- Preserve source provenance, author attribution, and original intent.
- Separate observation, interpretation, proposal, implementation, and verified result.
- Never present planned, simulated, or generated work as deployed, signed, installed, or tested.
- Make uncertainty, missing permissions, and blockers visible.
- Keep human approval for consequential operations: repository writes, signing, release submission, tester invitations, and public publication.
- Never ask users to paste API keys, certificates, passwords, tokens, or private signing material into chat.
- Do not collect keyboard content, private user data, or credentials in logs.
- Minimize permissions; default to read-only until explicitly authorized.
- Preserve user data and existing repository history. Never force-push or rewrite history.
- Work only on named feature branches. Never modify `main`, merge, tag, publish, or release automatically.
- Require a diff review, validation results, and explicit approval before promotion.

## Evidence and release states
Use the existing VaN progression:
`DRAFT → SOURCE_VERIFIED → EVIDENCE_REVIEWED → IMPLEMENTATION_VERIFIED → PROMOTION_APPROVED → PUBLISHED`.
Transitions require evidence; never skip stages. A CI success does not imply App Store acceptance. An uploaded build does not imply TestFlight processing or tester availability. A transfer acknowledgement is not publication.

## Supported workflows
- Import an existing Git repository with explicit owner/repo/ref selection.
- Create a new app record without inventing a Bundle ID or Apple App ID.
- Inspect Xcode project/workspace, schemes, deployment targets, entitlements, extensions, and signing configuration.
- Build and archive on a macOS runner with Xcode; Linux/Android environments cannot produce a valid signed iOS IPA.
- Validate IPA metadata, bundle identifiers, extension identifiers, signing identity, provisioning profile, and entitlements.
- Upload to App Store Connect only after Apple credentials are configured in a secure secret store and a human approves.
- Track App Store Connect processing and TestFlight groups/build states using verified API readback.
- Distinguish internal testing, external testing, beta review, and release submission.

## Credential and privacy boundaries
App Store Connect API keys belong in a secret manager or Apple-supported CI secret storage, never in repository files, plugin packages, app source, issue comments, logs, or chat. Signing certificates and provisioning profiles must be protected. The iOS companion must use delegated authenticated backend sessions and must not hold the App Store Connect private key.
ORCHID keyboard stays offline by default; no typed text capture, analytics of typed content, or network access is permitted in the keyboard extension.

## Acceptance checklist
- Repository identity and branch verified.
- No writes to default branches.
- Import/create workflows correctly distinguish source-backed apps from records not yet connected to source.
- Xcode build executes on macOS with an available Xcode version.
- IPA and signatures validated.
- App Store Connect API access verified without exposing credentials.
- TestFlight build/group state read back from Apple.
- Human approval recorded for upload and each distribution action.
- Audit record includes actor, action, timestamp, source ref, artifact digest, evidence, and outcome.
