# System Architecture

## Component Overview

```mermaid
flowchart TB
    subgraph MOBILE["Android Mobile Application"]
        UI[Mobile user interface]
        REPORTING[Emergency reporting]
        VOICE[Voice recording]
        FILES[File selection and transfer]
        LOCATION[Location service]
        TRIAGE[Priority recommendation]
        LOCAL_DB[(Local storage)]
        QUEUE[Priority transfer queue]
        PEER[Peer discovery and connection]
        RELAY[Store-and-forward relay]
        STATUS[Delivery status]
    end

    subgraph NETWORK["Nearby P2P Network"]
        NODE_A[Mobile device A]
        NODE_B[Mobile device B]
        NODE_C[Mobile device C]
        NODE_D[Relay-capable device]
    end

    subgraph RESPONSE["Response Side"]
        AUTHORIZED[Authorized responder]
        DISPATCH[Dispatch instruction]
        ACK[Response acknowledgement]
    end

    UI --> REPORTING
    UI --> VOICE
    UI --> FILES
    UI --> LOCATION

    REPORTING --> TRIAGE
    VOICE --> TRIAGE
    FILES --> LOCAL_DB
    LOCATION --> LOCAL_DB
    TRIAGE --> LOCAL_DB

    LOCAL_DB --> QUEUE
    QUEUE --> PEER
    PEER --> RELAY
    RELAY --> STATUS

    PEER <-->|Local peer-to-peer link| NODE_A
    PEER <-->|Local peer-to-peer link| NODE_B
    PEER <-->|Local peer-to-peer link| NODE_C
    PEER <-->|Local peer-to-peer link| NODE_D

    NODE_A --> NODE_B
    NODE_B --> NODE_C
    NODE_C --> NODE_D

    NODE_D --> AUTHORIZED
    AUTHORIZED --> DISPATCH
    DISPATCH --> ACK

    ACK --> NODE_D
    NODE_D --> NODE_C
    NODE_C --> NODE_B
    NODE_B --> NODE_A
    NODE_A --> STATUS
```

---

## Operating Modes

### Offline Mode

```text
User input
   ↓
Local storage
   ↓
Priority queue
   ↓
Nearby peer discovery
   ↓
P2P transfer
   ↓
Store-and-forward relay
```

### Connected Mode

```text
User input
   ↓
Local storage
   ↓
Available network route
   ↓
Configured response service
```

### Recovery Mode

```text
Queued incident
   ↓
Connectivity restored
   ↓
Pending data selected
   ↓
Data synchronized
   ↓
Delivery status updated
```