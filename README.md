# mridulk97.github.io

Personal academic website of Mridul Khurana: https://mridulk97.github.io

The site is plain HTML and CSS with no build step:

- `index.html`: the whole page
- `stylesheet.css`: styles
- `images/`: profile photo, paper thumbnails (320×320), and logos
- `assets/pdf/Mridul_Khurana_CV.pdf`: CV

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

On every push to `master`, `.github/workflows/deploy.yml` copies the files to the `gh-pages` branch, which GitHub Pages serves.

Built on [Jon Barron's website template](https://github.com/jonbarron/jonbarron.github.io).
