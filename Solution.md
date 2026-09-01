# Solution

DisasterMesh Sentinel turns nearby Android devices into temporary communication nodes.

A user can create an incident report containing:

- Text.
- Voice input.
- Location.
- Photos.
- Videos.
- Audio.
- Documents.
- Additional notes.

The report is structured, assigned a priority recommendation, saved locally, and placed into a transfer queue.

If a nearby peer is available, the application attempts to transfer the report. If the receiving device is capable of relaying, it can forward the package to another nearby device.

---

## Message Path

```text
Reporter Device
      ↓
Local Storage
      ↓
Priority Queue
      ↓
Nearby Peer
      ↓
Relay Device
      ↓
Another Peer
      ↓
Authorized Response Endpoint
```

---

## When Connectivity Returns

A device that regains Internet access can synchronize eligible incident information with the configured backend or response service.

```text
Offline Incident
      ↓
Local Queue
      ↓
Connectivity Restored
      ↓
Deferred Synchronization
      ↓
Response Endpoint
```

---

## What the Prototype Demonstrates

- Mobile emergency reporting.
- Local-first storage.
- P2P communication concept.
- Store-and-forward routing.
- Voice-based reporting.
- File transfer flow.
- Priority-aware incident handling.
- Response and dispatch workflow.