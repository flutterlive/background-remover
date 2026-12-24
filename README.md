# Free Background Remover

![Free Background Remover homepage](assets/og-image.png)

A free background remover website. Upload a photo and download a full-size
transparent PNG. No sign-up, no watermark. The AI runs inside the user's
browser, so images are never uploaded to a server.

Planned live URL: https://background-remover-free.vercel.app/

## Features

- Upload, drag and drop, or paste an image; batch mode for several images
- Transparent, white and custom color backgrounds
- Passport photo preset (413x531 px, white background)
- Signature transparent PNG preset
- Product photo preset
- Mobile-first, static HTML/CSS/JavaScript, no build step

## Run locally

Serve the folder (ES modules need http, not file://):

    python3 -m http.server 8000

Then open http://localhost:8000/

## How it works / licence

Background removal uses the open-source
[@imgly/background-removal](https://github.com/imgly/background-removal-js)
library (ISNet model, `isnet` best-quality model by default (Balanced `isnet_fp16` and Fast `isnet_quint8` options in the UI), loaded from the jsDelivr CDN; model
files are hosted by IMG.LY and cached by the browser after first use).

That library is licensed under **AGPL-3.0**. This website's source code is
therefore published openly on GitHub; this README carries the attribution.
If you reuse this code commercially without publishing your source, you need
a commercial licence from IMG.LY instead.

Background photos in `assets/backgrounds/` are from Unsplash (free to use
under the Unsplash licence), optimized to WebP and self-hosted.

## SEO tags

#AIwebsite #backgroundremover #removebackground #transparentpng
#passportphoto #onlineearning

Built by Rehman Flutter — Flutter app & website developer.
