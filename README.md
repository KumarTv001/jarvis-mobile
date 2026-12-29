# JARVIS Mobile (phone-first PWA starter)

## Publish with GitHub Pages from an Android phone
1. Create a GitHub repository named `jarvis-mobile` (private or public).
2. Extract this ZIP on your phone.
3. In the repository, use **Add file → Upload files** and upload `index.html`, `manifest.webmanifest`, `sw.js`, and this README from the extracted folder. Commit to `main`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for the Pages URL shown on that screen. Open it in Chrome on Android. Use Chrome menu → **Add to Home screen**.

## Gemini
Create an API key in Google AI Studio. In JARVIS, choose Cloud or Both, paste the key under AI configuration, and tap Save. The key is stored in browser local storage and sent directly to Google's Gemini API. This is a personal prototype, not a secure multi-user deployment. Never commit API keys to GitHub.

## Current limitations
- Speech recognition works while the page is open and the user taps Talk to JARVIS. Browser speech recognition is not a dependable always-on wake-word service.
- Local mode is an offline command fallback, not a full on-device language model.
- Native Android APK and persistent background wake-word service are separate next steps.
- Cloud AI requires internet and a valid Gemini API key; model availability and quotas are controlled by Google.
