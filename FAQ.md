# Frequently Asked Questions

## Does the application require the Internet?

The core reporting and local-storage workflow is designed to function without continuous Internet access. Some optional features, external services, synchronization, or connected response workflows may require connectivity.

## Can a message travel through multiple phones?

The architecture supports a store-and-forward relay model. Actual multi-hop behavior depends on the implemented Android communication layer and the devices used during testing.

## Can users send files?

The prototype includes a file-transfer workflow for supporting evidence. Supported formats, size limits, and transfer behavior depend on the implementation.

## Can users send voice reports?

Yes. A user can record a voice report. If transcription is available, the application may create a transcription for review while preserving the original audio where supported.

## Does AI make the final emergency decision?

No. AI output is an assistance mechanism for priority and classification. Authorized humans must make final response and dispatch decisions.

## Is this a real emergency service?

No. It is a hackathon prototype and must not replace official emergency services or certified emergency communication systems.

## Is the application production-ready?

No. Production deployment would require extensive reliability, security, privacy, accessibility, interoperability, and field testing.

## Where can I download the APK?

Visit the repository’s Releases page:

`[[RELEASE_URL]](https://github.com/Adityaraj-Gupta-JI/DisasterMesh-Sentinel/releases/tag/v0.2.0)`

## How can I report a security issue?

Follow the process in [SECURITY.md](https://github.com/Adityaraj-Gupta-JI/DisasterMesh-Sentinel/blob/main/SECURITY.md) and avoid posting sensitive information publicly.