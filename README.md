# Shasha

Shasha is a project for controlling household devices through conversation. Ask it to turn off the hall lights in your own words. If the room or the action is unclear, it asks a short question before preparing a request.

## First milestone

The local prototype handles simulated bedroom and hall lights. It proposes an action from a short sentence, checks a signed approval at the simulated gateway, and records the result. Tests cover altered requests, expired approvals, replay, and emergency lockdown across a restart. The prototype uses JavaScript, Node.js, SQLite, and Ed25519 signatures. It runs without paid services or connected home devices.

## Proposed device setup

- **iPhone** — Voice input through Siri or App Shortcuts, with a separate review of the exact action before approval.
- **Home computer** — Conversation and coordination. An optional OpenAI API integration would interpret requests and ask follow-up questions.
- **Android gateway** — Verify approval before running a supported operation. Provide a separate way to stop automation.

The first hardware pilot will focus on a single lighting workflow after device compatibility and recovery are verified. Native apps, hardware-backed approval, and physical-device control are planned work.

This repository contains the project overview. The prototype code is kept locally.
