# Shasha security design

The most important boundary is between deciding what the user meant and deciding whether to change a device. The orchestration service can suggest setting a light to off. The phone approves the exact action, and the gateway independently decides whether that approval is valid. The current gateway exercises this boundary against simulated state.

## Threat model

| Situation | Design response | Remaining exposure |
| --- | --- | --- |
| Malicious input or misleading model output | The service validates a limited schema. The phone builds the review text from typed fields, and the gateway applies its own allowlist. | A compromised proposal service can still flood or mislead the user with valid-looking proposals. Review integrity depends on the phone and what the user confirms. |
| Stolen proposal credential | The credential grants proposal access. The gateway requires an independently enrolled signing key and a fresh challenge. | Proposal access can still consume service resources and may contribute to cloud spending within configured limits. |
| Captured, modified, or misdirected approval | The gateway binds the command, audience, challenge and expiry to the signed bytes. It consumes each accepted challenge once. | Enrollment and the integrity of the gateway's own state are part of the trust boundary. |
| Compromised host or Android lab guest | The emulator stays in an isolated lab and handles simulated devices. A consequential adapter requires an independent execution boundary or approved provider-side confirmation. | The host administrator controls the emulator, its storage, and its management interface. |
| Tampered release or backup | Releases require an independently provisioned verification key. Ledger backups use authenticated encryption with a separate key. | An attacker controlling the running host as administrator can bypass local controls. Compromise of a signing or backup key requires a recovery process outside the affected host. |

## Proposal and network boundary

The Node service listens on loopback and exposes authenticated proposal endpoints. Requests have size, connection, and time bounds. Known commands use a deterministic parser. Optional cloud interpretation requires opt-in, and the server checks the result against allowlisted action types and parameters before returning it. The service has no approval signing keys or device execution routes. Free-form input sent to the optional provider can still contain sensitive information, so the deterministic path is the default for supported requests.

The remote phone path is designed around authenticated private HTTPS. The proposal credential authenticates access to that API. The approval signing key authorizes a specific device request. Keeping the two scopes separate limits what a stolen API credential can do. The Swift client has code for device-only Keychain storage and rejects redirects on the proposal connection. Private access and credential enrollment on physical devices remain verification gates.

Cloud requests reserve estimated spend in SQLite before the outbound call. When the provider omits usage, the estimate remains reserved. Production startup requires an initialized ledger. These checks enforce the app's local budget and leave the provider's billing controls as a separate limit.

## Approval, replay protection, and recovery

The Android gateway issues a single active challenge with a 30-second lifetime. The approval signs a canonical representation that includes the protocol domain and version, gateway audience, challenge, expiry, operation and parameters. Canonical encoding gives the Swift signer and Java verifier the same bytes. Binding the audience prevents an approval for one gateway from authorizing another. The app signs the exact typed action it presents for review.

The phone's approval code uses a biometric-gated hardware key with P-256. This follows the primitives available through Apple's Secure Enclave and allows the gateway to pin the expected public key and signature scheme. Pairing starts with fingerprint verification in the lab. Key enrollment on real devices still needs to be verified. [Apple CryptoKit Secure Enclave signing](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/signing/privatekey)

The gateway checks that an approval matches the exact pending request and verifies its signature before consuming the challenge or updating its persisted clock guard. Ordering matters because an invalid request should leave a legitimate pending approval usable. A single SQLite transaction consumes the authorized challenge and writes simulated state. A restart clears pending approvals and retains lockdown and revocation. The clock guard rejects backwards clock movement. A separately enrolled recovery key can request lockdown and has no authority to operate lights.

A future physical adapter will face a different failure case. A timeout could mean the device changed state and the reply was lost. The adapter should reconcile with device readback or a provider idempotency record, and report the outcome as indeterminate when neither can establish what happened. SQLite atomicity currently covers simulated state only.

## Release and backup integrity

The build produces a deterministic service artifact from a Git revision and release sequence. Activation requires a detached ML-DSA-65 signature checked against a separately provisioned public key. Startup rechecks the active artifact. Atomic selection keeps a partial update from becoming active. Sequence checks reject stale updates, while an explicit rollback can select a previously active signed release and preserve both the sequence guard and live spending ledger. The release signing key stays outside the service host. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

The ledger is backed up as a consistent SQLite snapshot and encrypted with AES-256-GCM using a dedicated key and a fresh nonce. Restore verifies the authentication tag and requires an empty target. Restoring an older snapshot can omit spend reservations made after the backup, so cloud calls are held for the restored UTC month. Application rollback and data recovery have different effects and run as separate procedures. [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)

ML-DSA protects release authenticity. Mobile approvals currently use P-256, and post-quantum transport is separate design work. For transport, the plan is to evaluate standardized hybrid key establishment through maintained TLS libraries and test interoperability before introducing a new policy. ML-KEM establishes shared secrets. ML-DSA signs artifacts. A migration needs to account for the role and key lifecycle of each primitive. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

## Verification and release gates

- **Exercised in development.** Swift-to-Java synthetic-key signing, mismatched approvals and audiences, expiry, replay, persistent lockdown and revocation, signed release startup and rollback, and tamper detection for encrypted backups. Android verification ran against native SQLite inside an emulator. Service restart and rollback ran on Debian amd64 in a container.
- **Before a physical lighting pilot.** Verify on-device biometric signing, pairing, private routing, and revocation. Exercise recovery after a lost reply from the real adapter. Measure boot recovery, sustained resource use and service reliability on the dedicated host, and complete an independent security review.
- **Before higher-consequence integrations.** Establish a separate trusted device or explicit provider-side confirmation and prove recovery for the specific operation. Vehicle access, driver invitations, and garage opening are outside the emulator's authority.
