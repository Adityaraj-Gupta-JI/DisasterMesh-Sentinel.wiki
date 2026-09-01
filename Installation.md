# Installation

## Requirements

- Android device or Android emulator.
- Android version: `[MINIMUM_ANDROID_VERSION]`.
- APK from the project release page.
- Required permissions for the tested features.
- Optional Internet access for connected or synchronization features.

---

## APK Installation

1. Open the project’s GitHub Releases page.
2. Download the latest APK.
3. Open the downloaded APK.
4. Allow installation from the relevant source if Android requests permission.
5. Install the application.
6. Launch DisasterMesh Sentinel.
7. Grant only the permissions required by the prototype.

---

## Build From Source

Clone the repository:

```bash
git clone [REPOSITORY_URL]
cd DisasterMesh_Sentinel
```

Open the Android project in Android Studio:

```text
[ANDROID_PROJECT_DIRECTORY]
```

Sync the project and build the selected variant:

```text
[ANDROID_BUILD_INSTRUCTIONS]
```

---

## Configuration

Copy the example configuration:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Never commit:

- API keys.
- Signing keys.
- Passwords.
- Private certificates.
- Real emergency data.