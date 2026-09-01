# Project Overview

## What Is DisasterMesh Sentinel?

DisasterMesh Sentinel is an Android-based emergency communication prototype designed for situations where ordinary communication infrastructure is unavailable or unreliable.

Instead of requiring every message to travel through a cellular tower and cloud server, the application allows nearby devices to exchange information directly or through relay devices.

---

## Main Objectives

- Support emergency reporting without continuous Internet access.
- Preserve emergency information locally.
- Prioritize urgent incidents over routine communication.
- Transfer text, voice, location, and files between nearby devices.
- Relay messages across multiple available devices.
- Deliver responses or dispatch instructions when a route becomes available.
- Synchronize information when connectivity returns.

---

## Primary Users

| User | Purpose |
|---|---|
| Affected person | Creates an emergency report or requests help. |
| Nearby helper | Receives or relays information to another device. |
| Relay participant | Allows the device to forward eligible messages. |
| Authorized responder | Reviews incidents and creates a response or dispatch instruction. |
| Project evaluator | Tests the prototype and observes the end-to-end workflow. |

---

## Design Principles

- Offline-first operation.
- Local data persistence.
- Peer-to-peer communication.
- Store-and-forward delivery.
- Priority-aware transfer.
- User confirmation.
- Human review for response decisions.
- Minimal dependency on centralized infrastructure.
- Clear separation between prototype functionality and production claims.