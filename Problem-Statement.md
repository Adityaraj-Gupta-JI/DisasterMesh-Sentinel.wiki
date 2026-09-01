# Problem Statement

During floods, earthquakes, fires, cyclones, infrastructure failures, and other emergencies, the communication systems people depend on may become unavailable.

## Connectivity Failure

Emergency communication may be disrupted by:

- Power failures.
- Damaged cellular towers.
- Network congestion.
- Internet-backhaul failures.
- Flooded or inaccessible infrastructure.
- Limited battery and charging availability.

## Information Loss

Important details may be scattered across:

- Phone calls.
- Chat messages.
- Social-media posts.
- Verbal communication.
- Unstructured voice recordings.
- Images without location or context.

## Lack of Local Coordination

People may be close enough to help one another physically, but there may be no shared communication layer to transfer structured emergency information between them.

## Core Gap

The normal communication path is often:

```text
Phone → Cell Tower → Internet → Server → Responder
```

When the infrastructure fails, the path disappears.

DisasterMesh Sentinel explores an alternative:

```text
Phone → Nearby Phone → Relay Device → Response Point
```