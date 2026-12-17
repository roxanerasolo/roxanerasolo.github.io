# InvestMatch website

The public site for InvestMatch, served by GitHub Pages at
https://roxanerasolo.github.io

- `index.html`: home page, with the interactive app tour, learning lab, pricing and FAQ
- `support.html`: help and contact (App Store Support URL)
- `privacy.html`: privacy policy (App Store Privacy Policy URL, and the app's paywall)
- `delete-account.html`: how to delete an account, in the app or by email (Google Play account deletion URL)
- `terms.html`: terms of use (linked from the App Store description and the paywall)
- `data-sources.html`: where the market data comes from
- `404.html`: shown for any page that does not exist

- `assets/img/`: app screenshots (full size, loaded when opened in the tour), `thumbs/` for the screen rail, the app icon, and `og.jpg`, the preview shown when the site is shared

Plain HTML, no build step. `.nojekyll` tells GitHub Pages to serve the files as they are.
