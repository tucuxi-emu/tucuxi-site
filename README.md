# tucuxi-site

Quarto source for the [Tucuxi](https://github.com/tucuxi-emu/tucuxi) website.
The built site is committed in `docs/`; GitHub Pages publishes `main` from
`/docs`.

## Edit

- `index.qmd` — page content
- `_quarto.yml` — site configuration
- `custom.scss` — theme colors and typography
- `assets/` — images used by the page

## Build

Install [Quarto](https://quarto.org/) 1.11.9, then:

```sh
quarto render
```

The output goes to `docs/`. For a live preview:

```sh
quarto preview
```

`CNAME` and `favicon.ico` are copied into the output as project resources.
