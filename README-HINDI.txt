BALAJI ENTERPRISES - SHOP MANAGER v12

Included:
- index.html and www/index.html (same v12 app)
- Capacitor configuration and package.json
- GitHub Actions workflow to build a debug APK

IMPORTANT:
1. This ZIP is a complete replacement project layout. Do not upload the outer folder as a nested folder inside the existing repository.
2. In the existing GitHub repository, replace root index.html, package.json, capacitor.config.json and .github/workflows/build-apk.yml with these files. Ensure www/index.html is also present.
3. Commit changes to main, then open Actions and run Android APK Build.
4. Download the APK from the successful workflow run's Artifacts section.

App notes:
- Existing modules from the supplied v10-based source are preserved.
- Voice Khata offers Hindi, English (India), Punjabi, Gujarati, Marathi, Bengali, Tamil, Telugu and Urdu speech-recognition choices; actual microphone recognition depends on browser/WebView/device support and permissions.
- Hindi/English OCR uses Tesseract. Handwriting mode is experimental and is not a dedicated handwriting-recognition model; always verify extracted names and amounts. OCR does not auto-save entries.
- This workflow creates a debug APK, not a Play Store-signed release APK.
