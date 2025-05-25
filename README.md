# old-photos-node-client

![status](https://img.shields.io/badge/status-early-orange)

Help for working out who is in an unlabelled family photo. This repo is a Node.js API client for owners of unlabelled photos, with the face search widget on the page.

> Early. It does what is described here and little else.

## Setup

1. Node 18 or newer; no dependencies to install.
2. Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Good to know

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

Ask relatives; they usually know.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- TypeScript declarations
- Streaming uploads
- CLI wrapper

## See also

API reference for the hosted FaceSeek search I mention in the docs: https://www.faceseek.online/resources#api

## License

MIT
