SPEAKRIGHT AI — PWA STARTER

WHAT'S INCLUDED
- index.html: app screens and layout
- style.css: pastel pink/white responsive design
- app.js: navigation, speech synthesis, optional browser speech recognition, demo counters
- manifest.webmanifest: installable app metadata
- sw.js: basic offline cache
- icon.svg: app icon

IMPORTANT LIMITATIONS
This is a working starter PWA, not yet a real AI pronunciation assessor.
Speech recognition availability depends on browser/device and may require internet.
The current progress counters reset when the page is reloaded.
The Google Fonts import requires internet; system fonts are used if unavailable.

HOW TO TEST ON A COMPUTER
1. Extract the ZIP.
2. Open a terminal/command prompt in the extracted folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in Chrome.
   (Opening index.html by double-clicking will not enable PWA install/service worker.)

HOW TO TEST ON ANDROID
1. Upload the extracted folder to a static hosting service that provides HTTPS
   (for example, GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the HTTPS site in Chrome on Android.
3. Open Chrome's three-dot menu and choose "Install app" or "Add to Home screen".
4. Confirm installation. SpeakRight should appear as an app icon.

NEXT DEVELOPMENT STEPS
- Deploy with HTTPS.
- Test installation and microphone permissions on Android.
- Add persistent progress storage.
- Connect a secure backend to a real pronunciation assessment / AI conversation service.
  Never put private API keys directly in app.js or other public frontend files.
