# KhataFlow — Ad-Free Firebase Cloud Ledger (Android & Web)

An ad-free Khatabook-style digital ledger (`Udhar Khata`) with real email accounts, Gmail password-reset links, **You Gave ₹ / You Got ₹** tracking, WhatsApp reminders, CSV/JSON export, 4-digit PIN lock, and Firebase Spark cloud sync.

## Features
- **Zero Ads**: Clean light-cyan & black interface with no banners or popups.
- **Real Email Accounts + Forgot Password**: Anyone can sign up with their real Gmail/email, verify their email, and reset forgotten passwords via Firebase's reset email.
- **Multi-Device Cloud Sync (Firebase Spark Free)**: Ledgers are stored per user in Cloud Firestore (`ledgers/{userId}`) with strict security rules, so users can log in on any Android phone or browser.
- **Customer Ledger**: Track `You Will Get` and `You Will Give`, search/filter customers, send WhatsApp reminders with your UPI ID, and export CSV reports.

## Step 1: Set Up Free Firebase Spark (2 Minutes, No Credit Card)
1. Go to [console.firebase.google.com](https://console.firebase.google.com) and create a project (stays on the free **Spark** plan).
2. In **Authentication → Sign-in method**, enable **Email/Password**.
3. In **Firestore Database → Create database** (Production mode), open the **Rules** tab and paste the contents of `firebase/firestore.rules`, then click **Publish**.
4. In **Project Settings → Your apps → Web app (`</>`)**, register a web app and copy `apiKey`, `authDomain`, and `projectId`.
5. Open `www/index.html`, find `DEFAULT_FIREBASE_CONFIG` near the top of `<script>`, and paste your `apiKey`, `authDomain`, and `projectId` so every user who installs your APK connects automatically!

## Step 2: Upload to GitHub & Auto-Build Android APK
1. Create a new repository on GitHub and push all files (including `.github/workflows/build-android-apk.yml`).
2. Open the **Actions** tab in GitHub, select **Build Android APK**, and download **KhataFlow-debug-apk** (`app-debug.apk`).

## Alternative: Build Locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
