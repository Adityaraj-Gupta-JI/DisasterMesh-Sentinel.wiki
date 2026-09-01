# File Transfer

## Supported Evidence

The application may support:

- Images.
- Videos.
- Audio recordings.
- Documents.
- Other explicitly permitted file types.

The actual supported formats depend on the Android implementation.

---

## Transfer Strategy

Emergency text, location, and priority information should be transferred before large attachments whenever possible.

```text
Incident metadata
      ↓
Priority and location
      ↓
Small text or voice data
      ↓
Large file metadata
      ↓
File chunks
      ↓
Integrity verification
```

---

## File Transfer Flow

```mermaid
flowchart TD
    START([Select supporting file]) --> METADATA[Read file metadata]
    METADATA --> VALIDATE{File permitted and valid?}

    VALIDATE -->|No| REJECT[Reject file and show reason]
    VALIDATE -->|Yes| HASH[Calculate file identifier and hash]

    HASH --> CHUNK[Split file into transfer chunks]
    CHUNK --> STORE[Store chunks locally]
    STORE --> INCIDENT_FIRST[Queue incident metadata before file]

    INCIDENT_FIRST --> PEER{Peer available?}
    PEER -->|No| WAIT[Keep file queued]
    WAIT --> PEER

    PEER -->|Yes| NEGOTIATE[Negotiate transfer]
    NEGOTIATE --> SEND_META[Send file metadata]
    SEND_META --> SEND_CHUNKS[Send available chunks]

    SEND_CHUNKS --> RECEIVE[Receiver stores chunks]
    RECEIVE --> CHUNK_CHECK{Are chunks valid?}

    CHUNK_CHECK -->|No| RETRY[Request missing or corrupted chunks]
    RETRY --> SEND_CHUNKS

    CHUNK_CHECK -->|Yes| ASSEMBLE[Assemble complete file]
    ASSEMBLE --> HASH_CHECK{Final hash matches?}

    HASH_CHECK -->|No| RETRY
    HASH_CHECK -->|Yes| ACK[Send file acknowledgement]

    ACK --> STATUS[Update delivery status]
    STATUS --> END([File transfer complete])
```

---

## File Safety

The implementation should:

- Restrict permitted file types.
- Limit file size.
- Validate file metadata.
- Avoid executable attachments.
- Verify transferred chunks.
- Verify the final file hash.
- Avoid storing files indefinitely.
- Avoid exposing private files to unauthorized peers.