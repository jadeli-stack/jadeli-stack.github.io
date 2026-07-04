# Jade Wei — personal website

A glassmorphism-style personal site built with plain HTML and CSS. No build step, no frameworks.

## Structure

```
index.html          Home — bio, highlights, contact links
research.html       Research interests, publications, talks & teaching
projects.html       Project portfolio
cv.html             CV page (+ link to PDF in assets/)
blog/index.html     Blog post list
blog/hello-world.html   Sample post — copy this file to write a new one
css/style.css       All styles (theme colors are variables at the top)
assets/             Put your photo (photo.jpg) and CV PDF here
```

## Editing

- **Fill in placeholders**: search for `[` in the HTML files — everything in square brackets is a placeholder, plus `YOUR_USERNAME` / `YOUR_PROFILE` in social links.
- **Add your photo**: drop `photo.jpg` into `assets/`, then in `index.html` replace the `<div class="avatar">JW</div>` with the commented-out `<img>` line above it.
- **Write a blog post**: copy `blog/hello-world.html`, edit the content, and add a row to the list in `blog/index.html`.
- **Change the theme**: edit the color variables at the top of `css/style.css` (`--blob-*` for the background colors, `--accent` for links/buttons).

## Preview locally

```bash
cd personal-website
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages (free)

1. Create a GitHub repo named `YOUR_USERNAME.github.io` (public).
2. Push this folder to it:
   ```bash
   cd personal-website
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
   git push -u origin main
   ```
3. Wait a minute or two — your site is live at `https://YOUR_USERNAME.github.io`.

(If the repo has a different name, enable Pages under **Settings → Pages → Deploy from branch → main**, and the site lives at `https://YOUR_USERNAME.github.io/REPO_NAME/`.)
