# QuitDays App Store Pages

Static pages for App Store Connect:

- Marketing URL: `https://seochanhee.github.io/nonsmoking-support/`
- Support URL: `https://seochanhee.github.io/nonsmoking-support/support/`
- Privacy Policy URL: `https://seochanhee.github.io/nonsmoking-support/privacy/`
- Release checklist: `APP_STORE_GLOBAL_RELEASE_CHECKLIST.md`
- Android/iOS UI alignment guide: `ANDROID_IOS_UI_ALIGNMENT_GUIDE.md`

## GitHub Pages setup

1. Use the public GitHub repository `seochanhee/nonsmoking-support`.
2. Upload the contents of this folder to the repository root.
3. Open `Settings` > `Pages`.
4. Set `Build and deployment` to `Deploy from a branch`.
5. Select branch `main` and folder `/root`.
6. Save and wait for GitHub Pages deployment.

Before submitting to App Store Connect, open both URLs in a private browser window.

## Pre-push content check

- Privacy page states that the policy applies worldwide.
- Privacy page discloses Firebase, Google AdMob / Google Mobile Ads, and Google User Messaging Platform data processing.
- Privacy page states that the current iOS version does not directly request ATT permission or directly access IDFA.
- Support and privacy pages include the medical disclaimer and data deletion request path.
- App Store Connect privacy answers should follow `APP_STORE_GLOBAL_RELEASE_CHECKLIST.md`; do not submit QuitDays as "Data Not Collected."
