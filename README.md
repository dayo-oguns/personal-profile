# Dayo Ogundipe — Software Engineer

A responsive personal portfolio built with HTML, CSS, and vanilla JavaScript. The entire site lives in [index.html](index.html), including the mountain illustration drawn with the Canvas API.

## Open locally

Double-click `index.html` to open it in a browser. On macOS, you can also run this command from the project folder.

```sh
open index.html
```

No installation, build step, server, or internet connection is required.

## Explore the portfolio

- **Theme** — The page starts with your system preference. Use the header toggle to switch between light and dark modes. The browser remembers your choice when local storage is available.
- **Accent color** — Select the color swatch in the header to change the dots after the initials and name, line beside the role, and illustrated sun. The same custom color applies in both themes. Use the reset arrow to restore each theme’s original color. Preferences stay in the visitor’s browser when local storage is available.

## Customize

Edit `index.html`, save it, and refresh the browser.

| To change | Where to edit |
| --- | --- |
| Name, initials, and role | `<title>`, `.brand`, `<h1>`, and `.role` |
| Introduction and skills | `.bio` and the list under Technical skills |
| Theme colors | CSS variables in `:root` and `.dark` |
| Mountain illustration | `landscape(dark)` |
