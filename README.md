# focus-sounds-share

Tiny redirect site for **Focus Sounds** mix sharing.

- `/m?s=<slots>` → opens the mix in the Focus Sounds Android app (`focus-sounds://mix?slots=<slots>`), or falls back to the Play Store after ~1.6s.
- `/` → redirects to the Play Store listing.
- `.well-known/assetlinks.json` (added in v0.1.2) enables Android App Links auto-verification so the link opens the app without a chooser.

Deployed via GitHub Pages from the `main` branch.
