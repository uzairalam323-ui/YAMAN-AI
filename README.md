# YAMAN AI

Android AI chat starter project with Urdu speech input and spoken replies.

## Requirements
- Android Studio with Android SDK
- JDK 17
- A publicly reachable HTTPS backend URL
- OpenAI API key configured on the backend (never put it in the Android app)

## Configure
1. Deploy `backend/` to an HTTPS host.
2. Set the `OPENAI_API_KEY` environment variable on that host.
3. If needed, set `OPENAI_MODEL` to a model available to your API account.
4. Change `API_BASE_URL` in `android/app/build.gradle.kts` to your backend URL, ending in `/`.
5. Push the contents of this folder to a GitHub repository, including the hidden `.github` folder.
6. Open the repository's Actions tab. The workflow builds a debug APK and uploads it as an artifact.

This is source code, not a precompiled APK. ChatGPT subscriptions and OpenAI API billing are separate.
