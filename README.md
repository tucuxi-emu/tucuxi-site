# tucuxi-site

Landing page for [Tucuxi](https://github.com/tucuxi-emu/tucuxi), an experimental
compatibility layer that runs Wii software in Wii U mode.

Static HTML and CSS, no build step and no external font or script dependencies.
Open `index.html` directly, or serve the directory:

```sh
python3 -m http.server 8000
```

Deploy by publishing the repository root with GitHub Pages. The intended custom
domain is `dev.tucuxi-emu.app`; that needs the Pages custom-domain setting and
DNS configured separately.

Content follows the project at v0.1.1. Images are copied from
`tucuxi/docs/images/` and credited upstream in `THIRD_PARTY.md`.
