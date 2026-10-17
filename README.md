# prathamwankhede.github.io

Personal portfolio site for Pratham Wankhede: Computer Science and Data Science at Rutgers ('27).

Live at https://prathamwankhede.github.io

## Structure

```
index.html                           the whole site: markup, styles and script
assets/Pratham_Wankhede_Resume.pdf   résumé linked from the About page
```

It is a single static page with hash routing (`#/`, `#/projects`, `#/about`). There is no build step and no dependencies apart from Google Fonts (Newsreader, JetBrains Mono).

## Editing

- Projects, experience and skills live in the `projects`, `jobs` and `skills` arrays in the `<script>` at the bottom of `index.html`.
- Colours and fonts are CSS variables at the top of the `<style>` block.
- To update the résumé, replace the PDF in `assets/` and keep the filename.

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```
