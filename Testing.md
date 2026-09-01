# Testing

## Functional Tests

- [ ] Application installs successfully.
- [ ] Application launches successfully.
- [ ] Emergency text report can be created.
- [ ] Voice recording works.
- [ ] Location can be attached.
- [ ] Valid files can be selected.
- [ ] Invalid files are rejected.
- [ ] Incident is saved locally.
- [ ] Incident enters the priority queue.
- [ ] Delivery status is displayed.
- [ ] Relay mode can be enabled.
- [ ] Response acknowledgement is handled.

---

## Offline Tests

- [ ] Disable Wi-Fi and mobile data.
- [ ] Create an incident.
- [ ] Confirm that local storage succeeds.
- [ ] Confirm that the incident remains queued.
- [ ] Restore a peer connection.
- [ ] Confirm that queued transfer resumes.
- [ ] Verify duplicate handling.
- [ ] Verify failed-transfer retry behavior.

---

## File Tests

- [ ] Small image.
- [ ] Large image.
- [ ] Audio file.
- [ ] Video file.
- [ ] Document.
- [ ] Unsupported extension.
- [ ] File larger than the configured limit.
- [ ] Interrupted transfer.
- [ ] Resumed transfer.
- [ ] Incorrect file hash.

---

## Voice Tests

- [ ] Microphone permission denied.
- [ ] Microphone permission granted.
- [ ] Short recording.
- [ ] Long recording.
- [ ] Transcription available.
- [ ] Transcription unavailable.
- [ ] User edits transcription.
- [ ] Original audio remains available.

---

## Security Tests

- [ ] No secrets committed.
- [ ] Permissions are requested only when required.
- [ ] Unauthorized access is rejected.
- [ ] Invalid input is handled.
- [ ] Sensitive logs are redacted.
- [ ] Real emergency data is not used.
- [ ] File types are restricted.
- [ ] File sizes are limited.
- [ ] Expired incidents are handled.