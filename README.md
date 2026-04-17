# Friday Announcement

A minimal Android app with a big red button that sends an HTTP POST to `https://temp.wallenborn.net/ding.php`.

## Building

```bash
./gradlew assembleDebug
```

The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## CI/CD

### Build Workflow
Every push to `main` and every pull request triggers a debug build and lint check. The debug APK is uploaded as a build artifact.

### Release Workflow
Push a version tag to trigger a signed release build and upload to Google Play:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Play Store Setup

Before the release workflow can upload to Google Play, you need to complete these one-time steps:

1. **Create a Google Play Developer account** at https://play.google.com/console ($25 one-time fee)

2. **Create the app** in Play Console with package name `net.wallenborn.ding`

3. **Create a Google Cloud service account**:
   - Go to Google Cloud Console → IAM & Admin → Service Accounts
   - Create a new service account
   - Create a JSON key and download it

4. **Grant Play Console access** to the service account:
   - Play Console → Users and permissions → Invite new users
   - Add the service account email with "Release manager" permissions

5. **Upload the first AAB manually**: Google Play requires the first upload to be done through the web console

6. **Generate a signing keystore**:
   ```bash
   keytool -genkey -v -keystore release.keystore -alias release -keyalg RSA -keysize 2048 -validity 10000
   ```

7. **Add GitHub Secrets** to your repository:
   - `KEYSTORE_BASE64`: `base64 -w 0 release.keystore`
   - `KEYSTORE_PASSWORD`: your keystore password
   - `KEY_ALIAS`: `release` (or whatever alias you chose)
   - `KEY_PASSWORD`: your key password
   - `PLAY_SERVICE_ACCOUNT_JSON`: contents of the service account JSON file
