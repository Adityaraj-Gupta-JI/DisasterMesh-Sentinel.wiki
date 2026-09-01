# Dispatch Workflow

## Purpose

The dispatch workflow describes how an authorized person responds after an incident reaches a response endpoint.

This prototype does not represent a real emergency dispatch service.

---

## Dispatch Flow

```mermaid
flowchart TD
    RECEIVED([Incident reaches response endpoint]) --> VERIFY[Verify package integrity]
    VERIFY --> VALID{Package valid?}

    VALID -->|No| REJECT[Reject and record failure]
    VALID -->|Yes| REVIEW[Review original incident]

    REVIEW --> PRIORITY[Review priority recommendation]
    PRIORITY --> LOCATION[Review location and evidence]
    LOCATION --> DECISION{Is response required?}

    DECISION -->|No| INFORMATIONAL[Mark as reviewed or informational]
    DECISION -->|Yes| RESOURCE[Select response or resource]

    RESOURCE --> DISPATCH[Create dispatch instruction]
    DISPATCH --> QUEUE[Queue response message]
    QUEUE --> ROUTE{Return route available?}

    ROUTE -->|No| WAIT[Keep response queued]
    WAIT --> ROUTE

    ROUTE -->|Yes| SEND[Send response through P2P route]
    SEND --> SOURCE[Reach reporting or relay device]
    SOURCE --> ACK[Record acknowledgement]

    ACK --> STATUS[Update incident status]
    INFORMATIONAL --> STATUS
    STATUS --> END([Dispatch workflow complete])
```

---

## Response States

```text
Received
Under review
Acknowledged
Response required
Dispatch created
Response queued
Response delivered
Incident resolved
```

---

## Human Responsibility

Only an authorized person should make final decisions about:

- Dispatch.
- Medical action.
- Evacuation.
- Resource allocation.
- Public warning.
- Incident closure.