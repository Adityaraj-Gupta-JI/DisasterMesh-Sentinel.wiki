# Priority and Triage

## Purpose

Priority handling helps urgent incidents move ahead of routine messages and large non-critical files.

The priority mechanism is an assistance layer. It must not replace responsible human review.

---

## Priority Categories

| Priority | Meaning | Example |
|---|---|---|
| P0 | Immediate threat to life | Person trapped or critically injured. |
| P1 | Urgent rescue or serious injury | Person requires immediate assistance. |
| P2 | Important support requirement | Shelter, food, water, or medical supply request. |
| P3 | Routine information | Non-urgent update or general message. |

---

## Triage Inputs

The recommendation may consider:

- Emergency words or phrases.
- Report category.
- Mention of injury or immediate danger.
- Number of affected people.
- Location.
- User-selected emergency type.
- Voice transcription.
- Attached evidence metadata.

---

## Triage Output

```json
{
  "incident_id": "DM-20260902-7F3A91",
  "category": "trapped_person",
  "priority": "P0",
  "urgency": "immediate",
  "confidence": 0.86,
  "requires_human_review": true
}
```

The values above are illustrative only.

---

## Human Review Rule

The application should clearly distinguish:

```text
Original user report
AI-assisted recommendation
Human-confirmed priority
Final response decision
```

The system should preserve the original report even if the recommendation is incorrect.

---

## Routing Behavior

A practical queue order may be:

```text
P0 incident metadata
P1 incident metadata
P2 incident metadata
P3 incident metadata
Critical voice or text content
Small supporting files
Large media files
Routine messages
```