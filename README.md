# iyou-apps.github.io: Play Logger links

Copy this folder's content to the root of the `iyou-apps/iyou-apps.github.io` repository (GitHub Pages,
branch `main`, root). It serves (partner-finder.md rev 34f):

- `/.well-known/apple-app-site-association`: iOS universal links for `/i/*` (team `GFFJDUZQK5`).
- `/.well-known/assetlinks.json`: Android App Links for `/i/*`. Replace the `REPLACE_WITH_…` fingerprints
  (Play Console > App integrity > App signing key SHA-256, plus the upload or debug key).
- `404.html`: every `/i/<code>` lands here without the app: the store of the phone. TestFlight: `https://testflight.apple.com/join/1sq9txgT`. Replace
  `REPLACE_WITH_PLAY_TEST_LINK` (also in `index.html`).
- `.nojekyll`: lets GitHub Pages serve `.well-known`.
