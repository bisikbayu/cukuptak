# CukupTak public website

Static website for GitHub Pages. Upload all HTML files, style.css and .nojekyll to the repository root. Settings > Pages > Deploy from a branch > main > /(root).

## Before public release
- Replace every REPLACE_WITH_SUPPORT_EMAIL with your real monitored contact email.
- Audit production APK/source for analytics, crash reporting, advertising, developer backend, Google OAuth scopes and profile fields, backup location and contents, Android automatic backup, notification access and processing, account creation and deletion. Update policy to explicitly describe actual collection, sharing, retention and deletion, including any SDKs and security measures. Do not assume absence of these features.
- Verify deletion steps with real test data and Google account. If app accounts are created, implement in-app and external deletion request mechanisms as required.
- Remove draft label and set actual effective date after review.
- Add privacy link inside app and submit public URL in Play Console.
- Update release notes only for verified released versions.
- Verify all links in an incognito browser.

References: https://support.google.com/googleplay/android-developer/answer/10144311 and https://support.google.com/googleplay/android-developer/answer/13327111 and https://developers.google.com/workspace/drive/api/guides/appdata
