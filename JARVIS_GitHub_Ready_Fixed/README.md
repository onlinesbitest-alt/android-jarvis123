# JARVIS Android starter — corrected build package

## GitHub setup
1. Upload the **contents** of this ZIP into the root of your GitHub repository. The repository root must show `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `app/`, and `.github/`.
2. Commit to the `main` branch.
3. Open **Actions** → **Build JARVIS APK** → **Run workflow**.
4. When the run succeeds, open that run and download the `JARVIS-Android-APK` artifact.

## Build configuration fixes in this package
- Correct workflow top-level `name` and `on` declarations.
- Explicit Java and Kotlin JVM target 17 in the Android module.
- Android Gradle Plugin 8.7.3 with Gradle 8.9.
- Gradle dependency caching through `gradle/actions/setup-gradle`.
- Four build attempts with increasing waits to ride out transient Maven Central HTTP 429 responses.

## Important feature status
This remains a **starter app**, not the complete JARVIS feature set. The current app has a basic native screen, Android speech-recognition intent, Android text-to-speech, a document picker, and service declarations/scaffolding. It does not yet implement Gemini chat, actual always-on wake-word detection, a complete file/media editor, recording suite, voice cloning, or full device-action automation. The microphone service explicitly does not detect “Jarvis”. Android background microphone and lock-screen behavior is restricted by Android and device-manufacturer policies.

No build can honestly be called bug-free until GitHub Actions compiles it and the resulting APK is tested on the target phone. Keep API keys out of a public GitHub repository.
