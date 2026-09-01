# User Workflow

## End-to-End User Journey

```mermaid
flowchart TD
    START([Open DisasterMesh Sentinel]) --> NETWORK{Network available?}

    NETWORK -->|Yes| CONNECTED[Start connected mode]
    NETWORK -->|No| OFFLINE[Start offline mode]

    CONNECTED --> PERMISSIONS[Check required permissions]
    OFFLINE --> PERMISSIONS

    PERMISSIONS --> PERMISSION_RESULT{Permissions available?}
    PERMISSION_RESULT -->|No| PERMISSION_HELP[Explain required permissions]
    PERMISSION_HELP --> PERMISSIONS

    PERMISSION_RESULT -->|Yes| HOME[Open mobile home screen]

    HOME --> ACTION{Select an action}

    ACTION --> REPORT[Create emergency report]
    ACTION --> MESSAGE[Send text message]
    ACTION --> FILE[Transfer a file]
    ACTION --> RELAY[Enable relay mode]
    ACTION --> INBOX[View received incidents]

    REPORT --> INPUT{Choose input}
    INPUT --> TEXT[Enter text]
    INPUT --> VOICE[Record voice]
    INPUT --> SOS[Trigger SOS]

    VOICE --> TRANSCRIPTION[Create or display transcription]
    TRANSCRIPTION --> VOICE_REVIEW[User reviews voice content]
    VOICE_REVIEW --> TEXT

    SOS --> LOCATION
    TEXT --> LOCATION

    LOCATION[Attach current or selected location] --> EVIDENCE{Add evidence?}

    EVIDENCE -->|No| INCIDENT
    EVIDENCE -->|Yes| SELECT_FILE[Select photo, video, audio, or document]
    SELECT_FILE --> VALIDATE[Validate file]
    VALIDATE --> VALID_FILE{File valid?}
    VALID_FILE -->|No| SELECT_FILE
    VALID_FILE -->|Yes| INCIDENT

    INCIDENT[Create incident package] --> PRIORITY[Generate priority recommendation]
    PRIORITY --> REVIEW[Show report and recommendation]
    REVIEW --> CONFIRM{User confirms?}

    CONFIRM -->|No| EDIT[Edit report]
    EDIT --> INCIDENT

    CONFIRM -->|Yes| SAVE[Save incident locally]
    SAVE --> QUEUE[Place incident in transfer queue]

    QUEUE --> PEER{Nearby peer available?}
    PEER -->|No| WAIT[Keep package locally and retry later]
    WAIT --> PEER

    PEER -->|Yes| HANDSHAKE[Establish peer connection]
    HANDSHAKE --> TRANSFER[Transfer incident data]
    TRANSFER --> RECEIVE[Receiving device validates and stores data]

    RECEIVE --> RELAY_CHECK{More relay hops required?}
    RELAY_CHECK -->|Yes| FORWARD[Forward through another peer]
    FORWARD --> PEER

    RELAY_CHECK -->|No| RESPONSE[Authorized user reviews incident]
    RESPONSE --> DISPATCH_CHECK{Response required?}

    DISPATCH_CHECK -->|No| ACKNOWLEDGE[Mark as reviewed]
    DISPATCH_CHECK -->|Yes| DISPATCH[Create dispatch instruction]

    DISPATCH --> RESPONSE_TRANSFER[Send response through available route]
    RESPONSE_TRANSFER --> ACKNOWLEDGE

    MESSAGE --> TEXT_MESSAGE[Compose message]
    TEXT_MESSAGE --> SAVE

    FILE --> SELECT_FILE
    RELAY --> RELAY_STATUS[Show relay status]
    RELAY_STATUS --> HOME
    INBOX --> HOME

    ACKNOWLEDGE --> END([Workflow complete])
```