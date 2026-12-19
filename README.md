# Soontech Browser

Browse the [Soontech Archive](https://soontech.org/browser/archives/) and its dictionary.

## Run locally

```sh
npm ci
npm run dev
```

Open `http://localhost:3000/browser/archives/`. The first run fetches the archive
indexes and generates thumbnails. Run `npm run images` to refresh those files.
Run `npm run build` for a static export to `out/`.

## Embed in another application

File cards open supported schematics, worlds and saved sessions in Crea in a new
tab. An embed host can
[override viewers by file type](EMBED_API_DOCUMENTATION.md#viewer-buttons) and
add import buttons. The parent helper and TypeScript declarations are in
`public/embed-api.js` and `public/embed-api.d.ts`. Use the `soontech-archive`
namespace.
