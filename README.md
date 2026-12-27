# Book My Stall — Android Java + Firebase

Repository-ready Android starter for apartment stall/event booking.

## Included features

- Vendor email/password registration and login
- Admin login using an account created manually in Firebase
- Admin event publishing
- Vendor event browsing and stall booking requests
- Admin approve/reject booking workflow
- Vendor booking history/status
- Firestore security rules
- GitHub Actions workflow to build a debug APK in the cloud

## 1. Create Firebase project

1. Open https://console.firebase.google.com/ and create a project named **Book My Stall**.
2. Add an Android app with package name exactly `com.darling.bookmystall`.
3. Download `google-services.json`.
4. In Firebase Authentication, enable **Email/Password** sign-in.
5. Create a Cloud Firestore database.
6. In Firestore Rules, publish the contents of `firestore.rules`.

## 2. Build an APK from GitHub using iPhone

1. Upload all files and folders in this project to a new GitHub repository (keep the folder structure).
2. In the repository, open **Settings → Secrets and variables → Actions → New repository secret**.
3. Set the secret name to `GOOGLE_SERVICES_JSON`.
4. Paste the full contents of the downloaded `google-services.json` file as the secret value and save.
5. Open the repository's **Actions** tab.
6. Select **Build Book My Stall APK** and tap **Run workflow** (or push a commit to `main`/`master`).
7. When the run succeeds, open it and download the `BookMyStall-debug-apk` artifact. The ZIP artifact contains `app-debug.apk`.

Do not commit `google-services.json` to a public repository. The workflow writes it from the private GitHub Actions secret during the build.

## 3. Create the first admin account

1. In Firebase Console → Authentication, manually create an email/password account for the administrator.
2. Copy that account's UID.
3. In Firestore, create collection `users`, then create a document whose ID is exactly that UID.
4. Add these fields:
   - `name` (string): `Administrator`
   - `email` (string): the admin email
   - `phone` (string): admin phone number
   - `role` (string): `admin`

Public registration in the app creates vendor accounts only. Never allow public registration to set `role` to `admin`.

## 4. Notes and limitations

- This is a functional starter implementation, not a production-ready commercial release.
- `quotedPrice` is only a vendor-entered quote; no payment is collected or verified.
- Before public launch, add server-side payment verification, email/phone verification, stronger input validation, admin audit logs, privacy policy, terms, pagination, and production testing.
- Do not place Firebase service-account keys or other private server credentials in the Android app.
- Firebase project configuration is specific to your Firebase project and is intentionally not included in this repository.
