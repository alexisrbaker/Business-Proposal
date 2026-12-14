# Business Proposal Gallery

A small Cloudflare Worker that serves a browser-local gallery for reviewing Add-In Fitness ad creatives.

## Privacy behavior

The public site serves only the gallery application. Selected photos and videos stay in the visitor's browser and are never uploaded or sent to the Worker. The repository currently contains no ad creative files.

## Review the attached archive

The original ZIP is about 504 MB. Extract it on your device, open the gallery, and choose the extracted folder. The viewer supports image and video files, filename search, and a larger preview. It skips other files.

## Run locally

Install Wrangler and dependencies, then run:

```sh
npx wrangler dev
```

## Deploy

Sign in to Cloudflare Wrangler, then run:

```sh
npx wrangler deploy
```

The Worker serves the static files in `public/`. No R2 bucket, database, login, or file-upload endpoint is configured.

## Limits

This gallery is for qualitative creative review. It does not connect to Meta Ads, track impressions, or estimate campaign performance. The user must select the local files each time the page is opened.
