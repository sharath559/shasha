# Shasha

Shasha turns a spoken household request into a specific action a person can review. If you say “turn off the light,” it asks which room. Once you say “hall,” the proposal asks to set the hall light to off. The first milestone exercises this workflow against simulated bedroom and hall lights.

## Architecture

```mermaid
flowchart LR
    A["iPhone · capture and review"] -->|"Request and clarification"| B["Home service · Node.js"]
    B -->|"Typed proposal"| A
    C["Android gateway · Java and SQLite"] -.->|"Approval challenge"| A
    A -.->|"Signed approval"| C
    C -->|"Verified command"| D["Simulated lighting state"]
```

The dashed paths show the logical approval exchange. The native lab uses a manual handoff. Automatic pairing and the on-device network path still need verification.

| Component | Responsibility | Development evidence |
| --- | --- | --- |
| iPhone app | Captures the request, shows the proposed action, and prepares biometric-gated signing with CryptoKit. | The Swift client exchanged authenticated proposals with Node. A synthetic P-256 key exercised the Swift-to-Java signature exchange. Secure Enclave signing on an iPhone is pending. |
| Home orchestration service | Resolves known commands, carries clarification context, validates proposals, and enforces limits for optional model calls. | The Node suite passed 34 tests on macOS ARM64 and in a Debian amd64 container. Model tests used simulated responses and failures. |
| Android gateway | Applies its own action policy, verifies the signed approval, and commits the simulated state change. | Tests on an Android API 36 Google Play emulator exercised the Java verifier and native SQLite state across replay, revocation, lockdown, and reopening. |
| Standalone simulator | Runs the complete simulated lighting workflow with local Ed25519 approvals. | A separate endurance run completed 1,000 signed operations and denied 1,000 replays. |

## Design decisions

- **Use explicit desired state.** “Set the hall light to off” is stable across retries. “Toggle the hall light” requires knowing which request already ran and can reverse the outcome on a second attempt. A hardware adapter still needs readback or provider-supported idempotency when delivery is uncertain.
- **Keep AI optional.** Known phrases follow a deterministic route. An opt-in model can interpret unfamiliar phrasing, within the same supported action schema. This lets the basic flow run offline and limits cloud cost and exposure.
- **Deploy the service independently.** Development and lab testing run on the development machine. The dedicated Intel MacBook is intended to run the orchestration service by itself, with separate configuration, credentials, and state. Signed updates and process recovery were rehearsed locally. Boot, sustained resource use, power recovery, and the production deployment on that host are pending.

The first hardware pilot is a single lighting workflow. Connecting more consequential devices requires a separate authorization and recovery review. See the [security design and verification scope](SECURITY.md).
