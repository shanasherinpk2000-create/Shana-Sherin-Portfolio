# Shana Sherin, portfolio

A single-page portfolio site: plain HTML, CSS and JavaScript with no build step.
GSAP and Three.js load from cdnjs, and fonts load from Google Fonts, so the site needs an internet connection.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `portfolio`).
2. Upload everything in this folder to the repository root (drag and drop the files in the browser, or use git). `index.html` must sit at the top level.
3. Go to **Settings, Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

Name the repository `<your-username>.github.io` to get the shorter address `https://<your-username>.github.io/`.
A custom domain can be added under Settings, Pages, Custom domain.

## Structure

- `index.html`: the whole site (styles, content and scripts).
- `img/<project>/`: project images. Each project folder has a `cover.jpg` used on the homepage.
- `images/designer.jpg`: About section portrait.
- `favicon.svg`, `.nojekyll`: Pages helpers.

## Editing

- Project titles, descriptions, tags, credits, image lists and Figma prototype links live in the `P` array inside the `<script>` in `index.html`.
- To add images to a project, drop them in its `img/` folder (name them `10.jpg`, `11.jpg`, and so on) and raise the count in that project's `seq(...)` call.
- The contact email is set in the `CONTACT_EMAIL` constant near the top of the script.
- Project order is set by the `ORDER` list in the same script.

Test locally by opening `index.html` in a browser, or run `python3 -m http.server` in this folder.
