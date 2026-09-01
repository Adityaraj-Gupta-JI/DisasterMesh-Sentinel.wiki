# Offline P2P Communication

## Purpose

The P2P layer allows nearby devices to exchange emergency information without requiring every device to have direct Internet access.

A message may be transferred directly or through one or more relay devices.

---

## Example

```text
Device A → Device B → Device C → Device D
```

Device A creates the incident. Devices B and C relay it. Device D is the first device able to deliver it to the authorized response side.

---

## Store-and-Forward Process

1. Create the incident locally.
2. Store the incident in the local database.
3. Add the incident to the priority queue.
4. Discover nearby devices.
5. Establish a compatible connection.
6. Transfer the incident package.
7. Verify the received package.
8. Store it on the receiving device.
9. Forward it if another hop is required.
10. Record the acknowledgement when available.

---

## Relay Eligibility

A device may relay a package when:

- The user has enabled relay mode.
- The device has sufficient battery.
- The device has enough storage.
- The package is not expired.
- The package has not already been received.
- The receiving device is compatible.
- The transfer is permitted by the application.

---

## Duplicate Prevention

Each incident should contain a unique incident identifier.

Example:

```text
incident_id = DM-20260902-7F3A91
```

The receiving device can use the identifier to avoid storing or forwarding the same incident repeatedly.

---

## Delivery States

```text
CREATED
  ↓
STORED_LOCALLY
  ↓
QUEUED
  ↓
TRANSFER_STARTED
  ↓
RECEIVED
  ↓
RELAYED
  ↓
DELIVERED
  ↓
ACKNOWLEDGED
```

Possible failure states:

```text
TRANSFER_FAILED
WAITING_FOR_PEER
EXPIRED
REJECTED
DUPLICATE
```

---

## Prototype Note

Actual peer-to-peer behavior depends on the Android implementation, device hardware, operating-system permissions, distance, interference, and supported connection technology.