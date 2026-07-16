# Notchy Privacy Notice

Last updated: July 17, 2026

Notchy is built without analytics, advertising SDKs, an advertising ID,
behavioral tracking, or a Notchy account.

## Data kept on your Mac

Preferences, permission state, file bookmarks, Clipboard history, Notchmarks,
and other feature state stay on the Mac. License keys, license instance IDs,
trial dates, and the most recent license validation record are stored in
macOS Keychain rather than UserDefaults. Notchy does not upload Clipboard
history, files, Calendar events, Reminders, media history, or Bluetooth data.

## Optional system permissions

- **Calendar:** reads upcoming events for the Notchpad agenda and meeting
  links. It does not create, edit, or upload events.
- **Reminders:** reads selected lists and completes an item only when the
  user enables editing and explicitly chooses completion.
- **Bluetooth:** reads connected headphone state and available battery data.
- **Focus Filter:** receives only the Focus name configured by the user.
- **Camera:** Camera Mirror displays a local mirrored preview only while the
  user opens that tool. Notchy does not add a recording output, save frames,
  or transmit camera data.
- **Screen & System Audio:** the optional live Now Playing equalizer reads
  short-lived system-audio samples to draw its bars. Samples are processed in
  memory and are not recorded, stored, or uploaded.
- **Accessibility:** when the user enables Notchy's replacement volume and
  brightness feedback, Accessibility lets Notchy intercept only the relevant
  system control keys so Apple's second HUD does not appear at the same time.
- **Input Monitoring:** optional global key/tap shortcuts may require macOS
  input permission. Trackpad and force-tap Labs controls are off by default.
  Notchy does not log or store typed text.

Permissions are requested only for features that need them and can be removed
at any time in System Settings. Notchy does not capture the screen.

## Network requests

- **License service:** commercial builds send the entered license key and a
  human-readable Mac instance label to Lemon Squeezy over HTTPS for activation,
  periodic validation, or deactivation. A returned customer email may be kept
  in the Keychain validation record so the app can identify the active
  purchase. Notchy does not operate its own license-account database.
  Invite-only beta builds are fully unlocked and do not contact the license
  service.
- **Updates:** Notchy checks the public GitHub Releases API for a newer build.
  Updates are never installed without an explicit user action.
- **Downloads initiated by the user:** opening a website, meeting link, or
  release uses the user's default browser or the appropriate macOS app.

Those service providers may receive ordinary connection information such as
an IP address under their own privacy terms. Notchy does not add tracking
identifiers to these requests.

## Website

trynotchy.com does not include analytics or advertising scripts. Its playful
royalty-free soundtrack begins only after the visitor opens the interactive
notch, pauses when the page is hidden, and can always be muted. The short
unlock chime is synthesized locally with the browser's Web Audio API.
The hidden “Catch Notchy” game stores only its high score in the visitor's
browser local storage. That score is not transmitted to Notchy or any third
party and can be removed by clearing site data for trynotchy.com.

The beta application collects only the fields shown on its form and stores
them in a private file outside the public website directory on Notchy's IONOS
hosting. It deliberately does not retain the applicant's IP address. Beta
application details are used only to select and contact testers and are
deleted when no longer needed, no later than 12 months after submission.

## Support

GitHub support issues are public. Do not include license keys, receipts,
personal file paths, or other private information. See [SUPPORT.md](SUPPORT.md)
for the safe support route.
