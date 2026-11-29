# aixisstudio.github.io

User-level GitHub Pages site for aiXis Studio.

The site is a single static `index.html` file with inline CSS. It has no
framework, build step, external font or JavaScript dependency. GitHub Pages
publishes it directly from the `main` branch.

## Local preview

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Editing

- Keep the page Wiretap-led, fast and dependency-free.
- Preserve responsive behavior and reduced-motion support.
- Do not add a build system unless the site outgrows the single-file design.
