# Auditory Cognition Group website

A single-page research lab website for GitHub Pages, with Home, Projects, People, Publications and Resources pages.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `my-lab-website`).
2. Upload `index.html`, this README and the whole `images/` folder to the repository.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/my-lab-website/`.

## Edit the content

Open `index.html` and find the block marked `EDIT YOUR CONTENT HERE`. Everything on the site comes from the `DATA` object:

- `lab`, `contact`, `funders`, `links`: group name, contact details, funders and footer links
- `tiles`: the four photo tiles on the home page
- `projects`: research themes, each with optional `img` and `caption`
- `people`: current members; set `pi: true` for the PI, `photo` points to an image in `images/`
- `alumni`, `join`: alumni list and the "Join us" text
- `publications`: grouped by theme; optional `v` (volume, pages), `doi`, `data` (OSF link), `press: true`
- `resources`: data, stimuli and code links (OSF, GitHub, etc.)

Photos and figures live in the `images/` folder; to add one, upload it there and point to it as `images/filename.jpg`.
