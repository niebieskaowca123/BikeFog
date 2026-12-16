# RideFog – setup guide

App name: **RideFog** (rename it in `manifest.webmanifest`, `config.js` and the `<title>` in `index.html`).

## 1. Make the APK with PWABuilder (pwabuilder.com)

PWABuilder turns a website into an Android app, so the files must be online first (free, about 5 minutes):

1. **Put the files online over HTTPS.** Easiest options:
   - **Netlify Drop:** go to app.netlify.com/drop and drag the *unzipped* `ridefog` folder in. You get a link like `https://something.netlify.app`.
   - **GitHub Pages:** create a repository, upload everything in this folder (the `.nojekyll` file too), then Settings -> Pages -> deploy from the main branch.
2. Go to **pwabuilder.com**, paste your link and press Start. It should find the manifest, the service worker and the icons.
3. Press **Package for stores -> Android**, choose a package ID like `com.yourname.ridefog`, and download. The zip contains the **.apk** (install it on your phone) and a **.aab** (for Google Play). **Keep the signing key it gives you.**
4. To hide the browser bar inside the app, follow the Digital Asset Links instructions that come with the download (a file called `assetlinks.json` that goes on your site at `/.well-known/assetlinks.json`).

Google login and friends only work when the app is opened from your https link (which is the case in a PWABuilder app). They do **not** work in tools that wrap a local ZIP inside a WebView, because Google blocks sign-in there.

## 2. Maps

- **OpenStreetMap** works immediately, no key. It is meant for light use; if the app gets popular, switch to a paid tile provider (the OpenStreetMap tile usage policy applies).
- **Google Maps:** in Google Cloud Console create a project, enable **Maps JavaScript API**, create an API key (a billing account is required; Google has free monthly usage) and **restrict the key to your website address**. Paste it in `config.js` (`googleMapsKey`) or in the app: Settings -> Map.
- The fog layer deliberately leaves the bottom strip clear so the map attribution stays visible. Do not remove that.

## 3. Google login + friends (Firebase, free tier)

1. console.firebase.google.com -> Add project.
2. Build -> **Authentication** -> Get started -> Sign-in method -> enable **Google**. Under Settings -> **Authorized domains** add your site (for example `something.netlify.app`).
3. Build -> **Firestore Database** -> Create database. Open the **Rules** tab, paste the contents of `firestore.rules`, Publish.
4. Project settings -> Your apps -> add a **Web app** -> copy the `firebaseConfig` object.
5. Paste it into `config.js` (`firebase: { ... }`) before uploading, or into the app: Settings -> Account.

Friend tags are handed out in order: `#A0001` ... `#A9999`, then `#B0001`, and so on (after `#Z9999` it continues with `#AA0001`). You add a friend by sending a request to their tag; they accept it.

## 4. Good to know

- **Tracking** works while the app is open. Android may pause location when the screen is locked or the app is in the background.
- **Crash alert / SOS:** a web app cannot send an SMS silently. The alert counts down (default 20 s, with beeps and vibration), then opens a ready-to-send message with your location and your contact's number. The call button dials your emergency number (default 112). Phones differ, so test it with *Settings -> Test crash alert*. It is a helper, not a certified safety device.
- **Vehicle specs** are typical values for each class. Edit them for your exact model, or tap *Search online* in the Garage.
- **Demo without GPS:** Settings -> Data -> *Simulate ride (demo)*.
- Rides and map progress are stored on the phone. Settings -> Data -> *Copy backup* saves them as text.
