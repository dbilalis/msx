# Stremio TV service for Media Station X

A [Media Station X](https://msx.benzac.de/info/) service that opens Stremio Web
on your TV as soon as MSX finishes loading.

> **Note:** You might want the [Stremio streaming service](https://www.stremio.com/download-service)
> running alongside this.

> **Update:** [Since April 30, 2024 Stremio is available on the LG Content Store for 2020+ models](https://blog.stremio.com/stremio-is-now-available-on-lg-tvs-for-models-2020/).
> This repo stays public as it's still useful for older TV models.

## Motivation

There is no official Stremio app for LG WebOS TVs (and other older smart-TV
platforms). The usual workarounds — casting, Chromecast, or the native browser —
are impractical, need extra hardware, or simply don't work on some sets.

## Solution

Media Station X is a cross-platform web app for building custom media pages. It
can be configured to open web pages (like Stremio Web) via a small JSON service.
This repo provides that service so MSX opens Stremio automatically on launch,
with no per-launch prompt.

## How it works

MSX loads [`start.json`](start.json), which points at
[`data/content.json`](data/content.json):

```json
{ "action": "link:https://web.stremio.com" }
```

That `action` is the Stremio URL MSX opens. Change it to retarget (e.g. the
Stremio v4 shell).

## Tutorial (written for LG WebOS, works on any device)

1. Create a [Stremio account](https://www.stremio.com/register).
2. Install [Media Station X](https://us.lgappstv.com/main/tvapp/detail?appId=464834) from the LG app store.
3. Launch Media Station X.
   ![MSX Start Menu](https://raw.githubusercontent.com/dbilalis/msx/main/imgs/msxmain.jpeg)
4. Go to **Settings → Validate Links → No**.
   ![MSX Validate Links Menu](https://raw.githubusercontent.com/dbilalis/msx/main/imgs/validadelinks.jpeg)
5. Go to **Settings → Start Parameter → Setup**.
   ![MSX Start Parameters](https://raw.githubusercontent.com/dbilalis/msx/main/imgs/startparam.jpeg)
6. Set the security lock (for HTTPS mode) and enter:
   ```
   dbilalis.github.io
   ```
7. Save — you're done.

## Disclaimer

I'm not the owner of any program or website referenced here. Stremio TV Web is an
unmaintained, outdated version of Stremio, so you may hit bugs that
[won't be fixed](https://www.reddit.com/r/Stremio/comments/1bjklx8/comment/kvv4qn4).

## References

- [Stremio](https://www.stremio.com/)
- [Stremio TV Web](https://tv.strem.io/)
- [Media Station X](https://msx.benzac.de/info/)
