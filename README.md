# Sota Free VPN — Android UI prototype

This is an Android WebView wrapper around the Sota-style interface prototype.
It is NOT a functioning VPN client: it does not create a VPN tunnel and the country
list is illustrative only. Do not rely on it for privacy or changing your IP.

## Build APK without Android Studio
1. Create a GitHub repository and upload all files from this folder.
2. Open the repository's Actions tab.
3. Run **Build Android APK** (or push to `main`).
4. Open the completed workflow run and download the `SotaFreeVPN-debug-apk` artifact.
5. Extract `app-debug.apk` and install it on the Android phone.

The app targets Android 6+ and should install on Android 13.
