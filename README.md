# SmartCreator Tools

Tiny, **100% client-side** studio tools for content creators. All processing happens in
the browser — **zero servers, zero uploads, zero cost**. A static site, built for GitHub
Pages at `https://smartcreator.tools`.

## The tools (3 categories, 8 modules)

- VIDEO — Audio Shorts (`audio-to-video/`), CapSplit (`video-splitter/`)
- IMAGE — InstaSharp (`photo-optimizer/`), StickerCraft (`sticker-generator/`), Smart Background Remover (`background-remover/`)
- BRAND & MARKETING — QR Studio (`qr-generator/`), CueSheet (`teleprompter/`), SoundByte (`audio-normalizer/`)

## Folder structure

```
smartcreator-tools/            <- repo root (this becomes smartcreator.tools)
|- index.html                  <- homepage (catalogue sorted into categories)
|- shared.css                  <- shared design system (every page links this)
|- 404.html                    <- error page (GitHub Pages serves it automatically)
|- CNAME                       <- the custom domain: smartcreator.tools
|- .nojekyll                   <- disables Jekyll processing (important!)
|- README.md
|- IMPLEMENTATION_PLAN.md       <- technical notes (not public content)
|
|- vendor/                     <- same-origin ffmpeg.wasm wrapper
|  |- ffmpeg.js
|  |- 814.ffmpeg.js            <- loads from NEXT TO ffmpeg.js, do not move it
|  |- util.js
|
|- audio-to-video/    index.html   (Audio Shorts)
|- video-splitter/    index.html   (CapSplit)
|- photo-optimizer/   index.html   (InstaSharp)
|- sticker-generator/ index.html   (StickerCraft)
|- background-remover/index.html   (Smart Background Remover)
|- qr-generator/      index.html   (QR Studio)
|- teleprompter/      index.html   (CueSheet)
|- audio-normalizer/  index.html   (SoundByte)
```

Relative links rely on this layout: the homepage links `./shared.css`, the subpages link
`../shared.css` and `../vendor/ffmpeg.js`. **Do not rename the folders**, or the links break.

## Deploying to GitHub

### A) From the browser (easiest)

1. GitHub -> **New repository**. If the domain is the `smartcreator.tools` apex, the repo
   name can be anything (e.g. `smartcreator-tools`). Make it **public**.
2. On the repo page: **Add file -> Upload files**, and drag in the **entire contents** of the
   package (including the folders). Important: `.nojekyll` and `CNAME` must be uploaded too.
3. **Commit changes**.
4. **Settings -> Pages -> Build and deployment -> Source: Deploy from a branch**,
   Branch: `main` / `/ (root)` -> **Save**.

### B) From the command line

```bash
cd smartcreator-tools
git init
git add .
git commit -m "SmartCreator Tools - static site"
git branch -M main
git remote add origin https://github.com/<username>/smartcreator-tools.git
git push -u origin main
```

Then: **Settings -> Pages -> Source: Deploy from a branch -> main / root**.

## Custom domain: smartcreator.tools

1. GitHub -> **Settings -> Pages -> Custom domain**: enter `smartcreator.tools`, **Save**.
   (This also manages the `CNAME` file; it is already included in the package.)
2. At your domain's DNS provider (where you bought `smartcreator.tools`), set:

   **Apex (`smartcreator.tools`) - four A records:**
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
   *(Optional IPv6 - four AAAA records:)*
   ```
   2606:50c0:8000::153
   2606:50c0:8001::153
   2606:50c0:8002::153
   2606:50c0:8003::153
   ```

   **`www` subdomain - CNAME:**
   ```
   www  ->  <username>.github.io
   ```

3. DNS propagation can take anywhere from a few minutes to 24 hours. After that, tick
   **Enforce HTTPS** on the GitHub Pages settings (the certificate is issued automatically).

> The DNS values come from GitHub's official documentation; verified mid-2026.

## Technical notes

- **Single-thread ffmpeg.wasm**: `audio-to-video` and `video-splitter` deliberately use the
  single-thread core. The multi-thread build would require `SharedArrayBuffer` (COOP/COEP
  headers), which GitHub Pages cannot send, so single-thread is **the only viable path**.
- **`.nojekyll`**: without it, GitHub Pages would run the files through Jekyll; `.nojekyll`
  guarantees everything is served as-is, untouched.
- **Full offline / self-hosted ffmpeg core (optional)**: `ffmpeg-core.js` and
  `ffmpeg-core.wasm` currently load from the jsDelivr CDN. To run with no external
  dependency at all: place the two core files in `vendor/`, and in the two ffmpeg pages set
  the `CORE_BASE` variable to `'../vendor'` (marked in the source comments).
- **Privacy**: no uploaded file (image, audio, video) ever leaves the browser.
