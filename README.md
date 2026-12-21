# Oregomoditse Makinta: Software Developer Portfolio

A personal portfolio for Oregomoditse Makinta, software developer based in Pretoria. Plain HTML, CSS and JavaScript, with no build step, so it runs on GitHub Pages as is.

## Structure

```
index.html          the whole page
css/style.css       styles (olive / cream / terracotta palette)
js/main.js          mobile menu, scroll reveals, stat counters, contact form
assets/img/         photos and project screenshots
assets/cv/          downloadable CV (PDF)
assets/leaf.svg     decorative botanical line art
.nojekyll           tells GitHub Pages to serve files as they are
```

## Run locally

```powershell
python -m http.server 5510
```

Then open http://localhost:5510.

## Publish on GitHub Pages

1. Create a repository on GitHub. Name it `moMakinta.github.io` to serve it at `https://momakinta.github.io/`, or give it any name to serve it at `https://momakinta.github.io/<repo-name>/`.
2. Push this folder:
   ```powershell
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/moMakinta/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: **Settings > Pages > Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save. The site is live a minute or two later.

## Editing content

All text lives in `index.html`, one commented block per section (hero, about, services, tech, work, experience, process, mentorship, contact, footer). To add a project, copy one `<article class="project">` block in the Work section.

The contact form opens the visitor's email app with the message filled in, because GitHub Pages has no server. To receive messages directly instead, point the form at a service such as Formspree or Web3Forms.
