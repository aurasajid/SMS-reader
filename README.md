# Messages

**Android SMS Management & Transaction Tracking**

Messages is an Android application designed to organize SMS messages, detect transaction-related messages, and synchronize supported data using Firebase.

The application uses a **Bring Your Own Firebase (BYOF)** model. Each user connects their own Firebase project, giving them control over their authentication and cloud data.

---

## Features

- **SMS Management:** Read and process SMS messages.
- **Transaction Detection:** Identify supported transaction messages.
- **Manual Transactions:** Handle transactions manually.
- **Firebase Integration:** Connect your own Firebase project.
- **Google Sign-In:** Authenticate using your configured Firebase project.
- **Cloud Synchronization:** Synchronize supported data across devices.
- **Offline Support:** Access locally stored data without an internet connection.
- **Background Sync:** Automatically retry synchronization when connectivity is restored.
- **Signing Information:** View the installed application's SHA-1 and SHA-256 fingerprints.

---

## Installation

1. Download the latest APK from the [GitHub Releases](../../releases) page.
2. Open the downloaded APK on your Android device.
3. Allow installation from the source if Android requests permission.
4. Complete the installation.
5. Open **Messages**.

---

# Initial App Setup

Before using Google Sign-In and cloud synchronization, configure your own Firebase project.

## Step 1: Create a Firebase Project

1. Visit [Firebase Console](https://console.firebase.google.com/).
2. Sign in with your Google account.
3. Select **Create a project**.
4. Enter a project name.
5. Complete the project creation process.

Each user should configure their own Firebase project.

## Step 2: Register the Android App

Inside Firebase Console:

1. Open your newly created Firebase project.
2. Select **Add app**.
3. Choose **Android**.
4. Enter the Android package name:

```text
com.sixu.smsread
```

5. Register the application.
6. Complete the registration process.

Make sure the package name matches exactly.

## Step 3: Enable Google Authentication

1. Open **Build → Authentication**.
2. Select **Get started** if required.
3. Open the **Sign-in method** section.
4. Select **Google**.
5. Enable Google Sign-In.
6. Save the configuration.

## Step 4: Configure Firebase in Messages

Open Messages and navigate to **Settings → Firebase Configuration**.

Enter the values from your Firebase project:

| Field | Where to find it |
|---|---|
| API Key | Firebase Project Settings |
| Project ID | Firebase Project Settings |
| App ID | Registered Android app settings |
| Messaging Sender ID | Firebase Project Settings |
| Storage Bucket | Firebase Project Settings, if required |
| Firestore Database ID | Firestore configuration, if supported |
| Google OAuth Web Client ID | Google Cloud OAuth configuration, if required |

Save the configuration and wait for validation to complete.

**Important:** Google Sign-In should only be available after a valid Firebase configuration has been saved.

## Step 5: Configure Firebase Authentication and Fingerprints

Firebase may require the signing certificate fingerprints of the installed application.

Messages provides the installed application's:

- SHA-1 fingerprint
- SHA-256 fingerprint

To find them:

1. Open Messages.
2. Navigate to the signing information section in the application.
3. Copy the displayed SHA-1 and SHA-256 values.
4. Open Firebase Console.
5. Navigate to **Project Settings → Your Apps**.
6. Select your Android application.
7. Add the corresponding SHA fingerprints.
8. Save your changes.

Different application builds may have different signing certificates. Make sure you register the fingerprints for the APK you installed.

## Step 6: Configure Cloud Firestore

If your Firebase project uses Cloud Firestore:

1. Open **Build → Firestore Database**.
2. Create a database.
3. Select your preferred database region.
4. Configure appropriate Firestore security rules.

Do not use unrestricted public database rules.

Your Firebase project must have the required permissions and configuration for the application's synchronization features.

## Step 7: Sign In

After completing Firebase configuration:

1. Return to Messages.
2. Open the sign-in screen.
3. Select **Sign in with Google**.
4. Choose your Google account.
5. Complete the authentication process.

Your account will authenticate against the Firebase project configured in the application.

---

## Synchronization

Messages supports cloud synchronization for supported application data.

- Synchronization requires a valid Firebase configuration.
- Internet access is required for cloud operations.
- Local data remains available when offline.
- Background synchronization can retry when connectivity becomes available.
- Avoid repeatedly triggering synchronization while an existing sync operation is running.

---

## Using a Different Firebase Project

You can configure a different Firebase project from Settings.

Before switching:

1. Make sure you understand which Firebase project is currently connected.
2. Save any information you need from the existing project.
3. Follow the application's project-switching confirmation.
4. Configure the new Firebase project.
5. Sign in again if required.

**Important:** Switching Firebase projects does not automatically transfer data between projects. Data stored in one Firebase project remains separate from data stored in another.

---

## Troubleshooting

### Google Sign-In is unavailable

Check that:

- Firebase configuration has been saved.
- Google Authentication is enabled.
- The Android package name is correct.
- Required SHA-1 and SHA-256 fingerprints have been registered.
- The Firebase configuration is valid.

### Google Sign-In fails

Check the signing fingerprints of the installed APK. Debug, release, and Google Play builds may use different certificates.

### Firebase connection fails

Verify:

- API Key
- Project ID
- App ID
- Messaging Sender ID
- Internet connection
- Firebase project configuration

### Synchronization is not working

Check:

- Internet connectivity.
- Firebase configuration.
- Google authentication status.
- Firestore security rules.
- Android background activity restrictions.

---

## Privacy & Security

- Each user connects their own Firebase project.
- The application does not require a shared developer-owned Firebase backend.
- Do not share your Firebase credentials or Google account passwords.
- Never share private signing keys or keystore passwords.
- Firebase security rules should restrict unauthorized access.
- SMS and transaction information should be handled responsibly.

---

## Support & Bug Reports

Found a bug or have a suggestion?

Please open an issue in the [GitHub Issues](../../issues) section.

When reporting a problem, include:

- Android version.
- Application version.
- A description of the issue.
- Relevant error messages or screenshots.

Do not include passwords, API secrets, private SMS contents, or personal transaction information.

---

## Disclaimer

Messages is provided as an application for SMS management and transaction tracking. Users are responsible for configuring and securing their own Firebase projects and protecting their personal data.

**Application Information**

| Property | Value |
|---|---|
| Application | Messages |
| Package Name | `com.sixu.smsread` |
| Firebase Model | Bring Your Own Firebase (BYOF) |
| Authentication | Firebase Authentication / Google Sign-In |

