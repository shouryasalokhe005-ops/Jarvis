JARVIS AI STARTER - PHONE FRIENDLY

Files:
- index.html: app interface and starter commands
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline cache
- icon.svg: app icon

IMPORTANT LIMITS:
This is a front-end starter prototype. It does not connect to an AI model, does not provide always-on wake-word listening, and cannot freely control Android settings or other apps. Browser speech recognition support varies. Do not paste secret API keys into index.html.

QUICK TEST:
Open index.html in a browser preview or serve the folder over HTTPS. Microphone and install features generally require HTTPS or localhost.

APK PATH:
1. Host the finished PWA on a public HTTPS URL.
2. Visit https://pwabuilder.com in Chrome.
3. Enter the hosted URL and let it validate the PWA.
4. Choose Package for stores > Android > Other Android.
5. Generate and download the package. Choose a signed package if you want to install the APK directly; keep signing credentials safe.
6. Extract the downloaded ZIP and install the APK on your phone. Android may ask you to allow installs from that browser or file manager.

PWABuilder packages a web app as a Trusted Web Activity. This is not a native Android app and cannot implement unrestricted always-on wake-word listening or deep device controls.
