# MaximilianHe.github.io

Personal website, live at https://maximilianhe.github.io.
Based on [Plain Academic](https://github.com/mavroudisv/plain-academic) (BSD-2, see `LICENSE.txt`).
Plain HTML: no build step. Push to `main` and the site updates in about a minute.

## Updating

| What | How |
|---|---|
| Profile, news, publications | Edit `index.html` |
| CV | Export PDF from Overleaf, overwrite `cv.pdf`, push |
| Photo | Replace `photo.jpeg` (square works best) |
| Blog post | See below |

## Adding a blog post

1. Write the post in LaTeX (Overleaf, or locally in `blog/src/<date-slug>/main.tex`).
2. Save the compiled PDF as `blog/<date-slug>.pdf`, e.g. `blog/2027-01-my-post.pdf`.
3. In `blog.html`, copy a `<div class="post">` block to the top of the list and edit the title, date, abstract and PDF link.
4. Commit and push.

Local compile: `cd blog/src/<date-slug> && latexmk -pdf main.tex && cp main.pdf ../../<date-slug>.pdf`

## Preview locally

    python3 -m http.server 8000   # then open http://localhost:8000
