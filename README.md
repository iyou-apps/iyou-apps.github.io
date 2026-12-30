# iyou-apps.github.io: Play Logger links

Copy this folder's content to the root of the `iyou-apps/iyou-apps.github.io` repository (GitHub Pages,
branch `main`, root). It serves (partner-finder.md rev 34f):

- `/.well-known/apple-app-site-association`: iOS universal links for `/i/*` (team `GFFJDUZQK5`).
- `/.well-known/assetlinks.json`: Android App Links for `/i/*`, with the Play app signing key's SHA-256
  (Play Console > Protected with Play > App signing). Builds signed another way (debug, `.dev`) open the page.
- `404.html`: every `/i/<code>` lands here without the app: the store of the phone. TestFlight: `https://testflight.apple.com/join/1sq9txgT`;
  Google Play internal test: `https://play.google.com/apps/internaltest/4701378054385886305`.
- `.nojekyll`: lets GitHub Pages serve `.well-known`.
