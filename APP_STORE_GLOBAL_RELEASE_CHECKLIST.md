# QuitDays Global Release Checklist

Use this before enabling all App Store countries and regions.

## Release Decision

Recommended availability: worldwide, after App Store Connect privacy answers are entered as below, public URLs are live, and signing/archive is verified in Xcode.

Do not submit as "Data Not Collected." QuitDays uses Firebase and Google Mobile Ads SDKs.

## App Privacy - Data Collection

Answer: Yes, this app collects data.

Recommended data types to disclose:

- Contact Info: None for in-app collection. Support email is handled outside the app; add it only if App Store Connect asks about support-channel data handling or the app later adds an in-app support form.
- Health: Do not select Health. Quit plan and nicotine self-check data is stored as app habit data and is not collected as clinical or HealthKit data.
- User Content: Other User Content, for optional community nickname/profile and user-provided motivation or wishlist text if disclosed as user-generated content.
- Identifiers: User ID, for Firebase anonymous UID and community profile records.
- Usage Data: Product Interaction, for Firebase Analytics and app interaction measurement.
- Usage Data: Advertising Data, for Google Mobile Ads / AdMob ad delivery and measurement.
- Diagnostics: Crash Data, for Firebase Crashlytics.
- Diagnostics: Performance Data, if Firebase/Google SDK diagnostics or performance-related telemetry is enabled.
- Other Data: Use only if App Store Connect requires it for Firebase/AdMob data not fitting the categories above.

For each selected type, answer consistently with the App Store Connect privacy questionnaire:

- Data is linked to the user when it is tied to the Firebase anonymous UID, community profile, crash session, or advertising identifier handled by Google SDKs.
- Use purposes should include App Functionality for quit plan/community data, Analytics for Firebase Analytics, Developer's Advertising or Third-Party Advertising for AdMob, and App Functionality or Analytics for diagnostics as applicable.
- Do not mark Sensitive Info, Health, Financial Info, Location, Contacts, Browsing History, or Search History unless a future app version adds those data types.

## Tracking

Current implementation decision: do not claim direct ATT or IDFA access in the current iOS app binary.

Current code state:

- No `AppTrackingTransparency` import or direct `ATTrackingManager.requestTrackingAuthorization` call.
- `NSUserTrackingUsageDescription` is removed from the iOS target.
- Google UMP consent flow is present.
- Debug uses a Google test banner ad unit.
- Release uses the production AdMob banner ad unit.

App Store Connect answer:

- If the submitted binary remains in the current state, do not answer that the app directly requests ATT permission or directly accesses IDFA.
- Select tracking only if you intentionally enable cross-app tracking, IDFA access, personalized ad tracking, or any Google AdMob configuration that meets Apple's tracking definition.
- If you enable tracking later, add ATT permission flow before submission and update this checklist, privacy policy, and App Store privacy labels.

## Medical / Health Review Notes

QuitDays is a wellness and habit-tracking app, not a medical device.

Suggested App Review note:

QuitDays helps users track smoke-free time, estimated saved money, cravings, reminders, widgets, and optional community motivation. The nicotine dependence feature is a self-check only and is not a medical diagnosis, treatment, or professional medical advice. The app does not use HealthKit and does not measure medical data from device sensors.

## Age Rating

Recommended age rating: do not mark as Kids Category.

The app discusses smoking and nicotine dependence and includes third-party advertising. It should not be positioned toward children.

## Countries and Regions

Recommended: enable all countries and regions only after:

- Privacy Policy URL is live.
- Support URL is live.
- App privacy labels are complete.
- App Review notes include the medical disclaimer above.
- Public privacy/support pages mention worldwide availability, Firebase/AdMob data processing, medical disclaimer, and data deletion request path.
- Archive signing works for both `NonSmoking` and `NonSmokingWidget`.

## Store Metadata

Use only English and Korean localizations first unless each additional language has been reviewed by a native or fluent speaker. The app binary may contain more localizations, but App Store metadata should stay limited to verified languages.

## URLs

- Marketing URL: https://seochanhee.github.io/nonsmoking-support/
- Support URL: https://seochanhee.github.io/nonsmoking-support/support/
- Privacy Policy URL: https://seochanhee.github.io/nonsmoking-support/privacy/
