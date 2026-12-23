# Messages

**An Android SMS management and transaction tracking application with user-owned Firebase integration.**

Messages is designed to read and organize SMS messages, detect transaction-related messages, and synchronize supported data with Firebase. Each user connects their own Firebase project instead of relying on a shared developer-owned backend.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Firebase Setup](#firebase-setup)
- [Google Sign-In Setup](#google-sign-in-setup)
- [Android SHA Fingerprints](#android-sha-fingerprints)
- [Build From Source](#build-from-source)
- [GitHub Actions](#github-actions)
- [Firebase Data Structure](#firebase-data-structure)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **SMS Management:** Read and process SMS messages with the required Android permissions.
- **Transaction Detection:** Identify supported transaction messages.
- **Manual Transactions:** Support manual transaction handling.
- **Firebase Integration:** Connect using your own Firebase project.
- **Google Sign-In:** Authenticate through the Firebase project configured by the user.
- **Cloud Synchronization:** Synchronize supported application data across devices.
- **Offline Support:** Keep local data available when an internet connection is unavailable.
- **Background Sync:** Use background synchronization and retry mechanisms.
- **Signing Fingerprints:** Display the installed app's SHA-1 and SHA-256 signing fingerprints.

## How It Works

Messages follows a **Bring Your Own Firebase (BYOF)** approach.

Instead of connecting every installation to one developer-owned Firebase project, each user configures their own Firebase project inside the application.

The general setup is:

1. Create a Firebase project.
2. Register the Android application.
3. Enable Firebase Authentication and Google Sign-In.
4. Enter the Firebase configuration in Messages.
5. Validate and save the configuration.
6. Sign in with Google.
7. Use the application's supported synchronization features.

**Important:** Firebase configuration must be completed before Google Sign-In becomes available.

## Requirements

### For users

- A compatible Android device.
- Internet connection for initial Firebase setup and cloud synchronization.
- A Google account.
- Your own Firebase project.

### For developers

- Android Studio.
- Git.
- JDK version compatible with the project's Gradle configuration.
- Android SDK and required build tools.
- An Android device or emulator for testing.

Check the project's Gradle wrapper and Android Gradle Plugin configuration for the exact required Java and Android SDK versions.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Navigate into the project directory:

```bash
cd YOUR_REPOSITORY
```

### 2. Open the project

1. Open Android Studio.
2. Select **Open**.
3. Choose the cloned project directory.
4. Allow Gradle to synchronize.
5. Install any SDK components requested by Android Studio.

### 3. Run the application

Connect an Android device with USB debugging enabled, or start an emulator.

Run the `app` configuration from Android Studio.

Alternatively, build a debug APK:

**Windows:**

```powershell
.\gradlew.bat assembleDebug
```

**Linux/macOS:**

```bash
./gradlew assembleDebug
```

The debug APK is normally generated under:

```text
app/build/outputs/apk/debug/
```

---

## Firebase Setup

Each user must configure their own Firebase project.

### 1. Create a Firebase project

1. Visit [Firebase Console](https://console.firebase.google.com/).
2. Sign in with your Google account.
3. Select **Create a project**.
4. Enter a project name.
5. Complete the project creation process.

### 2. Register the Android application

Inside your Firebase project:

1. Select **Add app**.
2. Choose Android.
3. Enter the Android package name:

```text
com.sixu.smsread
```

4. Register the application.
5. Complete the remaining setup steps.

Do not register a different package name unless you have also changed the Android application's `applicationId` and related configuration.

### 3. Enable Firebase Authentication

1. Open **Build → Authentication**.
2. Select **Get started**.
3. Open the Sign-in method section.
4. Enable **Google** as a sign-in provider.
5. Configure the required project settings.

### 4. Configure Firebase in Messages

Open the application and navigate to Settings.

Enter the configuration values requested by the application:

| Configuration | Description |
|---|---|
| API Key | Firebase Web API key |
| Project ID | Your Firebase project ID |
| App ID | Registered Android Firebase App ID |
| Messaging Sender ID | Firebase Cloud Messaging sender ID |
| Storage Bucket | Optional Firebase Storage bucket |
| Firestore Database ID | Optional database ID, if supported |
| Google OAuth Web Client ID | Required if the application's Google Sign-In implementation requests it |

Save the configuration and allow the application to validate it.

**Never use another person's Firebase credentials without authorization.**

### 5. Configure Firestore

If the application uses Cloud Firestore:

1. Open **Build → Firestore Database**.
2. Create a database.
3. Select the appropriate region.
4. Configure security rules according to the application's authentication and data-access requirements.

Do not deploy unrestricted public Firestore rules.

---

## Google Sign-In Setup

Google Sign-In depends on the Firebase project configured inside the application.

Complete the following steps:

1. Open Firebase Console.
2. Select your Firebase project.
3. Navigate to **Authentication → Sign-in method**.
4. Enable Google authentication.
5. Open the Android app settings in Project Settings.
6. Add the SHA-1 and SHA-256 fingerprints for the signing certificate used by your application.
7. Save the changes.

If your application requires a Google OAuth Web Client ID, obtain the appropriate client ID from the Google Cloud/Firebase configuration and enter it in the application.

Google Sign-In should remain unavailable until a valid Firebase configuration has been saved.

---

## Android SHA Fingerprints

Firebase uses signing certificate fingerprints to identify Android application builds for certain authentication and API integrations.

Messages can display the SHA-1 and SHA-256 fingerprints of the currently installed application.

### Find your debug certificate fingerprints

Run:

**Windows:**

```powershell
keytool -list -v -alias androiddebugkey -keystore "$env:USERPROFILE\.android\debug.keystore" -storepass android -keypass android
```

**Linux/macOS:**

```bash
keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore -storepass android -keypass android
```

Find the SHA-1 and SHA-256 values in the output.

### Important signing differences

Different distribution methods can use different signing certificates:

- Debug builds use the local debug certificate.
- Locally signed release builds use your release keystore.
- Google Play App Signing builds may use the Play app-signing certificate.

Add the fingerprints corresponding to the build installed on the device.

---

## Build From Source

### Debug build

**Windows:**

```powershell
.\gradlew.bat assembleDebug
```

**Linux/macOS:**

```bash
./gradlew assembleDebug
```

### Run unit tests

**Windows:**

```powershell
.\gradlew.bat testDebugUnitTest
```

**Linux/macOS:**

```bash
./gradlew testDebugUnitTest
```

### Release build

The exact release task depends on the Gradle configuration in this repository.

If an unsigned release task is configured, it can be invoked using:

```bash
./gradlew :app:assembleUnsignedRelease
```

For Windows:

```powershell
.\gradlew.bat :app:assembleUnsignedRelease
```

Check the Gradle build files for the available release tasks before running this command.

---

## GitHub Actions

The repository can use GitHub Actions to automate Android builds.

A release workflow may:

- Set up the Java and Android build environments.
- Restore Gradle dependencies.
- Run unit tests.
- Build the Android APK.
- Validate the generated APK.
- Sign the APK when signing is enabled.
- Upload the APK as a workflow artifact.

### Configure signing secrets

For signed release builds, add these secrets under:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret | Description |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Base64-encoded release keystore |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_ALIAS` | Release key alias |
| `ANDROID_KEY_PASSWORD` | Release key password |

Generate a Base64-encoded keystore locally. For example, in PowerShell:

```powershell
[Convert]::ToBase64String(
    [IO.File]::ReadAllBytes(".\my-upload-key.jks")
) | Set-Content -NoNewline ".\keystore-base64.txt"
```

Copy the contents of the generated text file into the corresponding GitHub secret.

**Never commit your keystore, passwords, or Base64-encoded keystore to the repository.**

Keep a secure backup of your release keystore. Losing it may prevent you from signing future updates with the same certificate.

---

## Firebase Data Structure

Messages is designed to preserve its existing Firestore data structure.

The transaction paths include:

### Unverified transactions

```text
pay/
└── unverified/
    └── {provider}/
        └── {senderNumber}/
            └── transactions/
                └── {trxId}
```

### Verified transactions

```text
pay/
└── {provider}/
    └── numbers/
        └── {senderNumber}/
            └── transactions/
                └── {trxId}
```

These paths are part of the application's existing data structure and should not be changed without coordinating with the website or other services that consume this data.

**Verification security:** The Android client must not independently mark transactions as verified. Verification should be handled by the authorized backend or website verification process.

---

## Security Considerations

Security is important because the application may process private SMS and financial transaction information.

- Do not commit Firebase credentials or private signing keys.
- Do not publish keystore passwords.
- Do not expose service-account private keys in the Android application.
- Do not use unrestricted Firestore security rules.
- Require appropriate authentication and authorization for cloud data.
- Do not allow the Android client to bypass transaction verification.
- Keep API keys and OAuth configuration restricted where supported and appropriate.
- Review Android SMS permissions and request only the permissions required by the application.
- Avoid logging private SMS contents or sensitive transaction information.
- Validate all data received from external services.

A Firebase API key is not a substitute for Firebase Security Rules or backend authorization.

---

## Troubleshooting

### Google Sign-In is unavailable

Check that:

- Firebase configuration has been saved.
- Firebase Authentication is enabled.
- Google is enabled as a sign-in provider.
- The Android package name is correct.
- Required SHA fingerprints have been added.
- The Google OAuth configuration is correct.

### Google Sign-In fails

Check the installed build's signing certificate. A debug APK and a release APK may have different fingerprints.

### Firebase connection fails

Verify:

- API Key.
- Project ID.
- App ID.
- Messaging Sender ID.
- Firebase project status.
- Internet connection.
- Authentication and Firestore configuration.

### Synchronization does not work

Check:

- Internet connectivity.
- Firebase configuration.
- Authentication state.
- Firestore security rules.
- Background execution restrictions.
- Application logs for synchronization errors.

### Gradle build fails

Try:

```bash
./gradlew clean
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat clean
.\gradlew.bat assembleDebug
```

Also verify the Java version and Android SDK configuration required by the project.

---

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request with a clear explanation.

Please avoid submitting private Firebase configuration, personal SMS data, signing keys, or credentials.

For bugs and feature requests, use the GitHub Issues section.

---

## License

This project is distributed under the license specified in the repository's `LICENSE` file.

If no license file is present, all rights remain with the copyright holder. Do not assume that the source code is open for redistribution or commercial reuse.

---

## Disclaimer

Messages is provided as a software project. Users are responsible for configuring and securing their own Firebase projects, protecting their data, and complying with applicable laws and platform policies.

**Project:** Messages  
**Package:** `com.sixu.smsread`  
**Firebase model:** Bring Your Own Firebase (BYOF)
