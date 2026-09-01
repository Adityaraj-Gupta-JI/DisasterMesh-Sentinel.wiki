# Voice Communication

## Purpose

Voice input allows a user to describe an emergency when typing is difficult, unsafe, or too slow.

The original audio should be preserved locally when the prototype supports audio storage.

---

## Voice Workflow

```mermaid
flowchart TD
    START([Choose voice report]) --> MIC{Microphone permission granted?}

    MIC -->|No| PERMISSION[Request microphone permission]
    PERMISSION --> MIC

    MIC -->|Yes| RECORD[Record voice message]
    RECORD --> STOP[Stop recording]
    STOP --> SAVE[Save audio locally]

    SAVE --> TRANSCRIPTION{Transcription available?}

    TRANSCRIPTION -->|Yes| CONVERT[Create transcription]
    TRANSCRIPTION -->|No| AUDIO_ONLY[Use audio as original report]

    CONVERT --> REVIEW[User reviews audio and transcription]
    AUDIO_ONLY --> REVIEW_AUDIO[User reviews audio and summary]

    REVIEW --> CONFIRM{User confirms?}
    REVIEW_AUDIO --> CONFIRM_AUDIO{User confirms?}

    CONFIRM -->|No| RECORD
    CONFIRM_AUDIO -->|No| RECORD

    CONFIRM -->|Yes| LOCATION[Attach location]
    CONFIRM_AUDIO -->|Yes| LOCATION

    LOCATION --> PRIORITY[Generate priority recommendation]
    PRIORITY --> QUEUE[Save and queue incident]
    QUEUE --> RELAY[Transfer through P2P route]
    RELAY --> END([Voice report submitted])
```

---

## Voice Data

A voice incident may contain:

- Original audio.
- Transcription.
- User corrections.
- Recording timestamp.
- Location.
- Priority recommendation.
- Transfer status.

---

## Failure Handling

If transcription is unavailable:

- Preserve the original audio.
- Allow the user to add a short text summary.
- Continue through the normal incident workflow.
- Do not discard the report solely because transcription failed.