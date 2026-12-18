# LedgerWise Android APK — GitHub Actions build kit

## Build your APK
1. Extract this ZIP.
2. Create a new GitHub repository (for example, `ledgerwise-android`).
3. Upload the contents of this folder to the repository root, including the hidden `.github` folder. Keep `www/` at the root.
4. Open the repository's **Actions** tab and enable workflows if asked.
5. Choose **Build LedgerWise Android APK** and click **Run workflow**. Pushing to `main` also starts a build.
6. When the run succeeds, open the run and download the `ledgerwise-debug-apk` artifact.
7. Extract the artifact and copy `app-debug.apk` to your Android phone. Tap it to install and follow Android's prompts.

## Notes
- This produces a debug APK for personal testing, not a Play Store release; it is not production-signed.
- I cannot run a workflow inside your GitHub account from this chat. GitHub Actions builds it after you upload the files.
- Finance records are stored locally on the device. There is no cloud sync, login, bank connection, encrypted backup, or live AI coaching. Test with sample data first and export backups.
