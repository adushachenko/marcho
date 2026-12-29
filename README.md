# marcho

Front-end starter project built with Gulp 4 and SCSS.

## Getting started

Install the dependencies with `npm install`, then run one of the tasks below.

| Command | What it does |
| --- | --- |
| `npx gulp` | Compiles SCSS and JS, starts a local server and reloads the page on changes |
| `npx gulp build` | Clears `dist`, optimizes images and copies the finished files there |

## Project structure

| Path | Contents |
| --- | --- |
| `app/scss` | SCSS sources: reset, variables, fonts, global styles, media queries |
| `app/js/main.js` | Main script, bundled with jQuery into `main.min.js` |
| `app/index.html` | Page markup |
| `dist` | Production build |
| `gulpfile.js` | Build configuration |
