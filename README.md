# Auralis Music — Android project

This ZIP contains the Android project and a GitHub Actions workflow that builds a debug APK.

## Upload to GitHub from your phone
1. Extract this ZIP on your Android phone.
2. In your GitHub repository, upload the **contents** of the extracted `AuralisMusic-ReadyToBuild` folder to the repository root. Do not upload the ZIP as one file.
3. Make sure `.github/workflows/build-apk.yml` is included. If your phone's file picker hides `.github`, create that folder and the `workflows` subfolder in GitHub, then create `build-apk.yml` and paste the workflow content from this project.
4. Commit the files to the `main` branch.

## Start and download the build
1. In the repository, open the Actions tab.
2. Select **Build Auralis APK**.
3. If the workflow has not started from your commit, choose **Run workflow**.
4. Wait for the run to finish successfully.
5. Open the completed run and download the `AuralisMusic-debug-apk` artifact. Extract the downloaded artifact ZIP to get `app-debug.apk`.

The APK is a debug build for testing and sideloading. It plays audio files stored locally on the phone; it does not provide an online licensed music catalogue.
