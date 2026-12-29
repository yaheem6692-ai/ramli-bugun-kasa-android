RAMLI (BUGUN KASA) — Android build project

This package includes the original standalone RAMLI HTML app and a fresh Capacitor Android build workflow.
It is intended to replace the previous Android wrapper project that produced a white screen.

To build on GitHub:
1. Upload/replace these project files in the root of the ramli-bugun-kasa-android repository.
2. Commit changes to the main branch.
3. Open GitHub > Actions > Build RAMLI Android APK and wait for the workflow to finish green.
4. Open the completed run, download RAMLI-BUGUN-KASA-Android-APK artifact ZIP.
5. Extract it and install app-debug.apk on the phone.

The workflow creates a fresh Android project each run, then syncs the www/index.html file into it.
