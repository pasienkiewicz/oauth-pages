# oauth-pages

Homepages and privacy policies for my personal Google OAuth apps. Google requires both before an
OAuth app can be published (*In production*), even one only its owner uses; without publishing, its
logins expire after 7 days. Served by GitHub Pages from `main`: https://pasienkiewicz.github.io/oauth-pages/

| App | Homepage | Privacy policy |
|---|---|---|
| pi-backup (rclone on my Raspberry Pi: a daily read-only copy of my Google Drive) | [pi-backup/](https://pasienkiewicz.github.io/oauth-pages/pi-backup/) | [pi-backup/privacy.html](https://pasienkiewicz.github.io/oauth-pages/pi-backup/privacy.html) |

## Adding an app

1. A folder named after the app, `<app>/`, with `index.html` (the app's name, as on its consent
   screen, what it does, and a link to `privacy.html`) and `privacy.html` (the scopes it asks for,
   what it does with the data, that nothing is shared, how to revoke access, a contact). Copy
   `pi-backup/` as a start, and link `../style.css`.
2. A line in the list in the top-level `index.html`, and in the table above.
3. In the app's Google Cloud project, *Google Auth Platform → Branding*: home page
   `https://pasienkiewicz.github.io/oauth-pages/<app>/`, privacy policy
   `https://pasienkiewicz.github.io/oauth-pages/<app>/privacy.html`, authorized domain
   `pasienkiewicz.github.io`.

Don't rename this repo or a folder while an app points at it: GitHub Pages doesn't redirect old URLs.
