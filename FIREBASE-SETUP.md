# Firebase Setup for Reliable Android Joining (5 minutes)

This version uses Firebase Realtime Database so Android (and all devices) can join reliably.

## 1. Create a free Firebase project
1. Go to https://console.firebase.google.com/
2. Click **Add project** → name it (e.g. `ccr-quiz`) → continue.
3. Disable Google Analytics if you want (optional).

## 2. Create a Realtime Database
1. In the left menu go to **Build → Realtime Database**.
2. Click **Create Database**.
3. Choose a location → **Start in test mode** (allows open read/write for the quiz — fine for a private workshop).
4. Copy the Database URL (looks like `https://your-project-default-rtdb.firebaseio.com`).

## 3. Get your config
1. Go to **Project settings** (gear icon) → **Your apps** → click the web icon `</>`.
2. Register an app (name it anything).
3. Copy the `firebaseConfig` object.

## 4. Paste into the quiz
Open `index.html` and replace the `firebaseConfig` placeholder near the top of the script with your real values (including the `databaseURL`).

## 5. Upload
Upload the updated files to your GitHub Pages repo. Done.

Players join with a simple room code. Host controls everything. Works on Android Chrome, Safari, desktop, etc.
