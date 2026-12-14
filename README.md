# My Fluid Log — website

Website for My Fluid Log, an iOS app: a home page and the app's Privacy Policy.

- [Home](https://contactmyfluidlog.github.io/legal/)
- [Privacy Policy](https://contactmyfluidlog.github.io/legal/privacy.html)

Plain HTML and CSS — no build step, no dependencies, no JavaScript. GitHub Pages
serves the `main` branch from the repository root, so anything pushed to `main`
goes live shortly after.

## Layout

| Path                | Purpose                                       |
| ------------------- | --------------------------------------------- |
| `index.html`        | Home page with app overview and disclaimer    |
| `privacy.html`      | Privacy Policy                                |
| `assets/styles.css` | Shared stylesheet for all pages               |

## Policy date

When the Privacy Policy's wording changes, update the date at the top of
`privacy.html`. The policy's "Changes to This Privacy Policy" section promises
this.

## Contact details

The contact email is in the Contact section of `privacy.html`. It also appears
in the footer of both pages, and is used twice each time — once as the
`mailto:` link target and once as the visible text. Change them all together.

## Editing

To change the site's colours, edit the `:root` block at the top of
`assets/styles.css`. Every page reads its colours from there.

To preview locally, open `index.html` in a browser — no server needed.

## Conventions

- **Don't rename `privacy.html`.** Its URL is set in the app and in App Store
  Connect, so renaming it breaks both.
- **Keep internal links relative**, so the site works both at the `github.io`
  address and on a custom domain.
- **Colours come from the app's palette.** Body text must meet WCAG AA contrast
  (4.5:1) against its background.
- **No analytics, trackers or third-party scripts.** This keeps the site in line
  with the Privacy Policy's promise of no tracking.
- **Check every page at phone width (about 390px)** — most visitors arrive from
  a link inside the app.

## App Store Connect

The Privacy Policy URL is required for the app listing. In App Store Connect,
open your app, then **App Privacy → Privacy Policy URL**, and enter the
`privacy.html` address above. Apple also requires an easy-to-find link to it
inside the app (App Review Guideline 5.1.1(i)).

There are no custom Terms & Conditions. When an app has no custom licence
agreement, Apple's
[standard licence agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
applies automatically, so leave **App Information → License Agreement** unset.
Apps with auto-renewable subscriptions must also link to Terms of Use;
My Fluid Log has none. The medical disclaimer lives on the Home page and in the
app's onboarding.
