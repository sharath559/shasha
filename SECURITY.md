# Shasha security design

Shasha separates interpreting a request, approving it, and acting on it. For example, “turn off the hall light” can become a proposal on the home server. The Android gateway verifies approval for that exact action before it changes state. The current gateway tests change simulated light state.

| Layer | What it does | Why it matters |
| --- | --- | --- |
| Home proposal service | Authenticates requests and turns them into a limited set of typed proposals. Optional AI interpretation requires opt-in and is checked again by application code. | A conversation, model response, or service credential cannot approve a device action. |
| iPhone approval | The app displays the action for review. Its signing code uses biometric-gated [Secure Enclave P-256](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/signing/privatekey). | The approval key stays on the phone. Signing the reviewed action binds the user's approval to a specific request. |
| Android verification | The gateway checks the enrolled key, exact action, intended gateway, single-use challenge, and expiry. It discards pending approvals after a restart. A separate recovery key can request lockdown. | A changed, replayed, or expired approval cannot authorize a new action. Lockdown and revocation persist across restarts. |
| Network and credentials | The home service listens on loopback. Remote iPhone access is designed for authenticated private HTTPS. Development and production use separate credentials. | Network reachability and proposal access carry different permissions from device approval. |
| Releases and backups | Release tooling verifies [ML-DSA-65 signatures](https://csrc.nist.gov/pubs/fips/204/final) with a separately provisioned public key. The spending ledger is backed up with AES-256-GCM and a separate key. | Release signatures verify the source of an update. Authenticated encryption protects ledger copies and detects changes. Release rollback preserves the live ledger. |

## Emulator boundary

The Google Play emulator is a test environment. The host administrator shares its trust boundary, so vehicle access, driver invitations, and garage opening remain disabled there. Consequential actions require an independent device or an approved provider-side confirmation.

## Verification status

Development checks covered signature binding, replay rejection, persistent lockdown, and release rollback. The Android gateway ran in an emulator. Physical iPhone signing, end-to-end private access, and live household workflows still require device testing. ML-DSA-65 applies to releases. The current mobile approval flow uses P-256, and post-quantum transport and mobile approval remain separate design work.
