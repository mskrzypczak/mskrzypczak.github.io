# mskrzypczak.github.io

The page of Michał Skrzypczak on GitHub: https://mskrzypczak.github.io/, with the list of the
projects, the homepage at the University of Warsaw and least-fixpoint games.

## Files

```
.
├── index.html     # the page
├── style.css      # the style of the page and of the pages of the projects
├── fonts/         # Fira Sans and Fira Mono, and their license OFL.txt
├── favicon.png    # the icon of the page
└── mu_icon.png    # the icon of least-fixpoint games
```

The page is published by GitHub Pages from the branch `main` (**Settings → Pages**: “Deploy from a
branch”).

## The style of the projects

The pages of the projects are published by the workflows of their repositories under the same
address: https://mskrzypczak.github.io/UWthesis/, https://mskrzypczak.github.io/BeamerikZ/ and
https://mskrzypczak.github.io/UWletterhead/. Each of them uses `style.css` and sets its own colour
and icon:

```html
<link rel="stylesheet" href="https://mskrzypczak.github.io/style.css">
<link rel="icon" href="favicon.png">
<style>
  :root { --accent: #8b1e3f; }
</style>
```

The colours are `#8b1e3f` (BeamerikZ), `#3a3a3a` (UWthesis), `#00447c` (UWletterhead) and
`#1b5e5a` (this page, the default of `style.css`). The icons (`favicon.png`, 64×64) are the
letters B, T, L and M in white Fira Sans SemiBold on a rounded square in these colours. In turn,
this page shows the logos and the pictures of the output published by the projects.

The fonts are Fira Sans 4.203 and Fira Mono 3.206 from [google/fonts](https://github.com/google/fonts/tree/main/ofl),
cut to the Latin letters (with the Polish ones) by [fontTools](https://github.com/fonttools/fonttools):

```bash
pyftsubset FiraSans-Regular.ttf --unicodes="U+0000-017F,U+2000-206F,U+20AC,U+2122,U+2190-2193,U+2212" \
    --no-hinting --flavor=woff2 --output-file=fonts/FiraSans-Regular.woff2
```

## The other projects

The list on this page is the only list of the projects:
https://www.mimuw.edu.pl/~mskrzypczak/projects/ redirects here. The older projects (from FoToPo to
KCE) keep their pages there, in `projects/<name>/`, together with the logos shown on this page
(also those of Fractalizer and the Person to Number Converter, which run at
https://mskrzypczak.mimuw.edu.pl/). The games BiNA and Bowtrix are on https://leastfixpoint.games/.
