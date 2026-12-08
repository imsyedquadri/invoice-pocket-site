# Invoice Pocket website

Plain HTML/CSS: no build step. Open `index.html` in a browser to preview.

| Page | Purpose | Used for |
|---|---|---|
| `index.html` | Landing page | App Store **Marketing URL** |
| `privacy.html` | Privacy policy | App Store **Privacy Policy URL** (required) |
| `support.html` | Help & contact | App Store **Support URL** (required) |
| `terms.html` | Terms of use | Needed once subscriptions are added |

## Before going live
1. Replace every `SUPPORT_EMAIL` with your real support email address (in `privacy.html`, `support.html`, `terms.html`).
2. When the app is live, replace the "Coming soon on the App Store" buttons in `index.html`
   with Apple's official **Download on the App Store** badge (from Apple's marketing resources)
   linking to your App Store page.

## Hosting (free)
The main project is private, so the site is published from a separate **public** repository
(GitHub Pages on private repositories needs a paid GitHub plan):

1. Create a public repository, e.g. `invoice-pocket-site`.
2. Put the contents of this `website/` folder in it.
3. Repository **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.
4. The site appears at `https://<github-username>.github.io/invoice-pocket-site/`.

A custom domain (e.g. `invoicepocket.app`) can be connected later in the same Pages settings.
