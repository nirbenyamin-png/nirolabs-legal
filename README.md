# nirolabs-legal

Public legal pages for Niro Labs apps, hosted as a static site on GitHub Pages.

Published URL (once Pages is enabled):
`https://nirbenyamin-png.github.io/nirolabs-legal/`

## ⚠ Publication gate

- The legal pages may be published and used for development, TestFlight, and OAuth provider configuration.
- Protely must not be submitted for public store release or made generally available until in-app account deletion is implemented and tested.
- Before public release, the deletion sections in `protely/privacy.html` and `protely/terms.html` must be updated from future tense ("will be able to") to present tense ("can delete") once the feature is implemented and tested.
- `nirolabs.apps@gmail.com` is not an account-deletion workflow — it is for privacy and support questions only.

This repository currently hosts legal pages for one app:

- **Protely** — Intelligent Protein Tracking (`/protely/`)

Additional apps will be added under their own subdirectories (e.g. `/otherapp/`) as they exist. This repository does not include pages for apps that do not exist yet.

## Structure

```
index.html            Niro Labs app directory (lists available apps)
styles.css            Shared stylesheet used by all pages
README.md             This file
protely/
  index.html          Protely landing page
  privacy.html        Protely Privacy Policy
  terms.html          Protely Terms of Use
```

The site uses plain HTML and CSS. There is no build step, no JavaScript, no npm, no framework, no analytics, no cookies, no external fonts, and no third-party dependencies.

## Preview locally

Open `index.html` in a browser directly (double-click, or `file://` open). All internal links are relative and work from the local filesystem.

To browse Protely's pages directly, open `protely/index.html`.

## Publish on GitHub Pages

These steps may be used now for development, TestFlight, and OAuth provider configuration.
See the publication gate above for what must happen before Protely's public store release.

1. Push this repository to GitHub.
2. In the repository on GitHub, go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and folder to `/ (root)`, then save.
5. Wait for GitHub Pages to publish. The site will be available at:
   `https://nirbenyamin-png.github.io/nirolabs-legal/`

Individual pages:

- `https://nirbenyamin-png.github.io/nirolabs-legal/` — Niro Labs app directory
- `https://nirbenyamin-png.github.io/nirolabs-legal/protely/` — Protely landing
- `https://nirbenyamin-png.github.io/nirolabs-legal/protely/privacy.html` — Privacy Policy
- `https://nirbenyamin-png.github.io/nirolabs-legal/protely/terms.html` — Terms of Use

## Placeholders and updates required before public store release

- **`nirolabs.apps@gmail.com`** — appears on every page (footer and contact sections). Replace all occurrences with the real contact email address. This address is for privacy/support questions only, not account deletion.
- **Deletion section tense** — once in-app account deletion is implemented and tested, update the deletion sections in `protely/privacy.html` and `protely/terms.html` from future tense to present tense (see the publication gate above).
- **"Last updated" dates** — update on each substantive change.

Search across the repository for `nirolabs.apps@gmail.com` to confirm every occurrence has been replaced.

## Not legal advice

These pages are product drafts written by the app developer. They are not legal advice and have not been reviewed by an attorney. Please have them reviewed before relying on them for a public app store release.
