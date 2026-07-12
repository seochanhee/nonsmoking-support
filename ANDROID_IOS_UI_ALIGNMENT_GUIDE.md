# Android and iOS UI Alignment Guide

Use this guide when deciding whether Android should exactly match the current iOS QuitDays interface.

## Decision

Align Android with iOS at the product and navigation level, but keep platform-native implementation details.

Do not include the full Android UI shell rewrite in the current iOS App Store release preparation. The Android change should be planned as a dedicated Android UI release because it touches navigation, first-run routing, toolbar actions, community refresh behavior, profile editing, and bottom ad clearance.

## Target Information Architecture

Both platforms should expose the same four primary areas:

- Status
- Community
- Effects
- Settings

Secondary actions should live under Settings unless they are contextually needed from a primary screen:

- Quit-smoking setup and edit
- Nicotine dependence self-check
- Know-how / tips
- Invite or share
- App review
- App information

## iOS Direction to Preserve

iOS is the better direction for the current product because it keeps the first-run user on the main value screen and shows setup as part of the Status experience.

Keep these iOS patterns:

- Bottom tab navigation for the four primary areas.
- Status remains the first selected tab even when quit settings are missing.
- Missing quit settings should be handled with an inline setup card or setup sheet, not a redirect that hides the Status value proposition.
- Profile editing should be discoverable from Status and Community.
- Community should be a primary tab with clear loading, empty, profile, ranking, and refresh states.
- Bottom banner ads must reserve layout space so tab content is never hidden.

## Android Current Gap

The Android app is currently drawer-first. That is functional, but it no longer matches the iOS product direction.

Known gaps to address in a dedicated Android UI pass:

- Replace drawer-first navigation with bottom navigation for Status, Community, Effects, and Settings.
- Move secondary drawer items into Settings.
- Change fresh-install routing so Status is still visible and the setup prompt is shown inline.
- Move profile editing from the drawer header to visible Status or Community actions.
- Rework Community from a grid-like secondary drawer screen into a primary ranking and motivation screen.
- Keep the existing ad monetization path, but make bottom banner clearance explicit in every primary fragment.

## Release Risk

Do not treat the Android alignment as a cosmetic patch.

The Android shell change affects:

- MainActivity navigation state
- Back behavior
- Toolbar and share visibility
- First-run setup routing
- Community refresh and rewarded ad flows
- Profile edit entry point
- Fixed bottom ad layout

Ship it only after validating fresh install, saved-user launch, profile edit, community refresh, rewarded refresh, status sharing, ad loading, and back navigation.

## Recommendation

For the current App Store release:

- Proceed with iOS release preparation.
- Keep Android code unchanged unless a blocking bug is found.
- Document the Android UI alignment as the next Android product release.

For the next Android release:

- Implement bottom navigation and iOS-aligned information architecture.
- Keep Android Material behavior, system back handling, and native ad implementation platform-specific.
- Verify Android and iOS parity by user journey, not by pixel-perfect screenshots.
