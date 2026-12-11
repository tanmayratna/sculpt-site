# Sculpt website

Home page and privacy policy for the Sculpt app, served by GitHub Pages:

- https://tanmayratna.github.io/sculpt-site/
- https://tanmayratna.github.io/sculpt-site/privacy/

The source copy lives in the private sculpt repo under `site/`. Keep both the same, and update the policy date when it changes.

The home page is a launch page with app screens (`assets/screens/`, cut from renders of the app's own code with sample data), art in `assets/art/` and styles in `assets/launch.css`. Keep the `google-site-verification` meta tag in `index.html`.

## Android download

The Download button links to `https://github.com/tanmayratna/sculpt-site/releases/latest/download/Sculpt.apk`. Publish each release APK as a GitHub Release on this repository with the file named exactly `Sculpt.apk`, and the link always gives the newest one.
