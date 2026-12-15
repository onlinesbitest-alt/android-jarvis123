# JARVIS rebuilt Android starter

This is a fresh native Android starter and APK build workflow.

## Build from GitHub
Upload the CONTENTS of this ZIP into the ROOT of a GitHub repository (not the ZIP as a nested archive). The repository root must contain `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `app/`, and `.github/`.
Open Actions and run **Build JARVIS APK**. Download the `JARVIS-Android-APK` artifact from a successful run.

## Honest feature status
Included: native Android shell, cyan HUD starter, Android speech-to-text intent, Android TextToSpeech, file picker, VoiceInteractionService declarations, and foreground microphone-service scaffold.
Not yet implemented: actual offline always-on "Jarvis" keyword detector, Gemini API/backend conversation, full file/media editor, media recording suite, voice cloning, full app/call/SMS/WhatsApp/YouTube automation, custom waveform animation, and tested lock-screen wake flow. The service scaffold does NOT detect the word Jarvis. Android/OEM background microphone rules apply.
Do not place API keys in public source repositories. Voice cloning must use the user's own voice or explicit consent.
