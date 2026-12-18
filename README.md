# PPAY Gateway Demo (Android / Capacitor)

This is a **demo-only** PPAY-style wallet interface with a User App and Master Admin Panel.

## Demo login
- User: `9876543210` / PIN: `1234`
- Admin: `admin` / PIN: `123456`

## Included
- Black & gold responsive UI
- User dashboard and simulated wallet balance
- Simulated add-money, send-money and recharge flows
- Local transaction history
- Basic demo admin activity overview
- Capacitor Android project setup
- Firebase placeholders (disabled)

## Important limitations
- No real UPI, bank, wallet, recharge operator or payment gateway is connected.
- Transactions are simulations and data is stored locally on the device/browser.
- The admin login is a demo-only local check, not secure authentication.
- Do not enter real customer, bank, card, UPI PIN, OTP or other sensitive data.
- Before any live launch, use a licensed payment provider, server-side verification, Firebase Authentication/custom claims or equivalent role-based access, secure database rules, audit logs and a security review.

## Build Android APK
1. Install Node.js LTS and Android Studio.
2. Extract this ZIP and open a terminal in the project folder.
3. Run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
4. In Android Studio, wait for Gradle sync.
5. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

The debug APK is normally created under `android/app/build/outputs/apk/debug/`.
