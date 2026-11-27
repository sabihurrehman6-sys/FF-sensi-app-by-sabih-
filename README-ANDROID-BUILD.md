# Build SensiLab APK from Android (no PC)

This project includes a GitHub Actions workflow that builds the APK in GitHub's cloud.

## Steps
1. In your Android browser, sign in/create a GitHub account at https://github.com.
2. Create a new repository. Name it `SensiLab`, choose Private or Public, and create it.
3. Open the new repository and use **Add file → Upload files**. Upload all files and folders from the `sensilab_flutter` project, including the hidden `.github/workflows/build-apk.yml` workflow folder. If the mobile uploader does not show hidden folders, use the GitHub web editor to create `.github/workflows/build-apk.yml` and paste the workflow content from that file.
4. Commit the uploaded files to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build SensiLab APK** if shown, then tap **Run workflow**. (A push to `main` also triggers a build.)
6. When the run finishes with a green check, open that run. Scroll to **Artifacts** and download `SensiLab-release-apk`.
7. Extract the ZIP artifact, tap `app-release.apk`, and allow Android to install from your browser/files app if prompted.

## Workflow file
`.github/workflows/build-apk.yml` automatically runs `flutter pub get`, `flutter build apk --release`, and uploads the APK as a downloadable artifact for 14 days.
