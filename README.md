# Hello Desert

Minimal Android app (Kotlin + Gradle): one screen showing **"Hello desert"**
on a sand-colored background.

## Build

Trigger: any `push` (or manual `workflow_dispatch`) runs
`.github/workflows/build.yml`, which builds `assembleDebug` and uploads
`hello-desert-debug-apk` as a workflow artifact.

Local build (needs Android SDK + JDK 17):

```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```
