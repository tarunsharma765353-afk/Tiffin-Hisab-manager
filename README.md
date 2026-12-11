# Tiffin Hisab Manager

Mobile-first green-and-white tiffin accounting app starter.

## Included
- Customer records
- Daily Lunch/Dinner entries
- Extra items and customer-specific rates
- Collection and outstanding-balance views
- Firebase Web App configuration for project `tiffin-hisab-manager`

## Important
This is web-app source code, not an APK. The Android APK still needs a separate Android packaging/build step. Do not treat GitHub upload or GitHub Pages hosting as an APK build.

## Firebase setup
1. In Firebase Console, confirm Phone sign-in is enabled.
2. Add the eventual hosting domain to Authentication > Settings > Authorized domains.
3. Publish the supplied `firestore.rules` in Firestore Rules.
4. Test OTP login on the hosted HTTPS site.

Firebase Web API configuration is included. Never add service-account JSON, private keys, passwords, or OTPs to this repository.

## Admin phone
The configured admin phone is `+919602765353`. Confirm the app's admin authorization logic and Firestore rules before storing real customer data.
