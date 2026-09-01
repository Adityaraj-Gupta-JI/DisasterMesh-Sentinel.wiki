# Incident Reporting

## Report Components

An incident report may contain:

| Component | Description |
|---|---|
| Incident ID | Unique identifier for the report. |
| Text | User-entered emergency description. |
| Voice | Original voice recording, when provided. |
| Transcription | Text representation of the voice recording, when available. |
| Location | Current or manually selected location. |
| Timestamp | Time at which the report was created. |
| Attachments | Photos, videos, audio, or documents. |
| Priority | Priority recommendation and supporting information. |
| Status | Current delivery or response state. |

---

## Report Creation Flow

```mermaid
flowchart TD
    START([Start incident report]) --> TYPE{Select input type}

    TYPE --> TEXT[Enter text]
    TYPE --> VOICE[Record voice]
    TYPE --> SOS[Trigger SOS]

    VOICE --> TRANSCRIBE[Create transcription if available]
    TRANSCRIBE --> REVIEW_VOICE[Review transcription and audio]
    REVIEW_VOICE --> CONFIRM_VOICE{Confirm voice report?}

    CONFIRM_VOICE -->|No| VOICE
    CONFIRM_VOICE -->|Yes| LOCATION

    TEXT --> LOCATION[Attach location]
    SOS --> LOCATION

    LOCATION --> FILE_OPTION{Attach evidence?}

    FILE_OPTION -->|No| STRUCTURE[Build incident structure]
    FILE_OPTION -->|Yes| ATTACH[Attach file]
    ATTACH --> VALIDATE[Validate file]
    VALIDATE --> VALID{Valid file?}

    VALID -->|No| ATTACH
    VALID -->|Yes| STRUCTURE

    STRUCTURE --> PRIORITY[Generate priority recommendation]
    PRIORITY --> USER_REVIEW[User reviews report]
    USER_REVIEW --> CONFIRM{Confirm report?}

    CONFIRM -->|No| EDIT[Edit report]
    EDIT --> STRUCTURE

    CONFIRM -->|Yes| SAVE[Save locally]
    SAVE --> QUEUE[Add to priority queue]
    QUEUE --> END([Ready for transfer])
```

---

## Report Status

A report can have one of the following statuses:

```text
Draft
Saved locally
Queued
Transferring
Received by peer
Relaying
Delivered
Acknowledged
Dispatched
Resolved
Expired
Failed
```

---

## User Confirmation

The user should have an opportunity to review:

- Text.
- Voice transcription.
- Location.
- Attachments.
- Priority recommendation.
- Recipient or relay status.

The application must not silently alter the original emergency information.