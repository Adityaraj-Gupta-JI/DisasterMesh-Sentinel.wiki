# Security and Privacy

## Prototype Status

DisasterMesh Sentinel is a hackathon prototype. It has not been certified for real-world emergency communication or public-safety deployment.

---

## Data Principles

- Use synthetic data during testing.
- Do not upload real emergency records.
- Do not store unnecessary personal information.
- Do not expose private locations unnecessarily.
- Preserve user control over recordings and files.
- Avoid sensitive data in logs.
- Delete test data after evaluation.

---

## Sensitive Information

Never commit or publish:

- API keys.
- Passwords.
- Authentication tokens.
- Keystores.
- Private keys.
- Real names linked to emergencies.
- Medical records.
- Private images or videos.
- Exact location histories.
- Production database exports.

---

## AI Safety

AI-assisted output may be wrong or incomplete.

AI may suggest:

- Category.
- Urgency.
- Priority.
- Extracted entities.
- Possible duplicate reports.

AI must not independently authorize:

- Medical decisions.
- Emergency dispatch.
- Evacuation orders.
- Law-enforcement action.
- Public warnings.
- Resource allocation.

---

## Vulnerability Reporting

Report security concerns privately according to the repository’s [SECURITY.md](https://github.com/[OWNER]/[REPOSITORY]/blob/main/SECURITY.md).

Do not publish sensitive vulnerability details in a public issue.