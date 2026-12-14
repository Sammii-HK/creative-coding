# Contributing

Bug reports, accessibility fixes and improvements to the gallery and study controls are all welcome. For a larger change, such as a new study, please open an issue first.

## Set up

Use Node `^20.19`, `^22.12` or `24` and newer (required by JSDOM). `npm start` also needs Python 3.

```sh
npm ci --ignore-scripts
npm run build
npm test
npm run lint
npm start
```

Then open http://127.0.0.1:4824.

## Where to make changes

| To change | Edit | Then run |
| --- | --- | --- |
| Titles, descriptions or categories | `studies.json` | `npm run build` |
| Gallery page markup | `scripts/build-gallery.mjs` | `npm run build` |
| Gallery search and filters | `gallery.js` | `npm test` |
| Study controls and keyboard support | `study-shell.js` | `npm test` |
| Styles | `gallery.css` | `npm start` and check by eye |
| Icons | `scripts/vendor-icons.mjs` | `npm run vendor:icons` |
| p5.js version | `package.json` | `npm install`, then `npm run vendor:p5` |

`index.html`, `study-data.js`, `study-icons.js` and `icon.svg` are generated, so do not edit them by hand.

## Changing a sketch

Each sketch is the inline script in its `experiment-NN.html` file. `studies-source-manifest.json` records a SHA-256 hash of that script, and `npm run lint` fails if the two differ. This catches accidental changes. If your change is deliberate, update the hash in the manifest in the same commit and say why in the pull request.

To print the new hash, replacing `01` with the study number:

```sh
node -e 'const s=require("fs").readFileSync("experiment-01.html","utf8");for(const m of s.matchAll(/<script\b[^>]*>([\s\S]*?)<\/script>/gi))if(m[1].trim())console.log(require("crypto").createHash("sha256").update(m[1]).digest("hex"))'
```

## Adding a study

The collection is currently fixed at fifteen. A sixteenth would also need changes to the count in `scripts/check-pages.mjs`, the wording in `scripts/build-gallery.mjs` and the counts in `tests/gallery.test.mjs`.

## Pull requests

- Keep each pull request to one change.
- Run `npm test` and `npm run lint` before opening it.
- Check keyboard use and both light and dark colour schemes if you touch the interface.
- Add a screenshot or recording for visual changes.

## Licence

Code contributions are accepted under the [MIT licence](LICENSE). The source photograph and images made from it are not covered by it.
