# Vendored libraries

Bundled with the site so lessons render when a CDN is blocked (common on school networks). No build step.

| File | Library | Version | Source |
|---|---|---|---|
| `marked-18.4.1.umd.js` | [marked](https://github.com/markedjs/marked) (MIT, see `marked-LICENSE.md`) | 18.4.1 | `lib/marked.umd.js` from the npm package |

## Updating marked

1. Pick a release at least two weeks old: `npm view marked time`.
2. `npm pack marked@X.Y.Z`, then copy `package/lib/marked.umd.js` to `assets/vendor/marked-X.Y.Z.umd.js`.
3. Update the `<script>` tag in `index.html` and this table, and delete the old file.
4. Run `make serve` and open a few lessons to check they render.
