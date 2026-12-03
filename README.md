# EventMedia.Asia website

A responsive, image-led static website for EventMedia.Asia.

## Files

- `index.html` — page structure and content
- `styles.css` — responsive styling
- `script.js` — mobile navigation and footer year
- `assets/ema.svg` — supplied EventMedia.Asia logo
- `assets/hero-event.webp` — supplied event photograph

## Preview locally

Open `index.html` in a browser. No build tools or dependencies are required.

## Deploy with Cloudflare Pages

1. Push the contents of this folder to the `main` branch of `bkkphoto/eventmedia-asia`.
2. In Cloudflare, create a Pages project and connect the GitHub repository.
3. Choose `main` as the production branch.
4. Leave the build command empty.
5. Set the build output directory to `/` (or `.` if the interface requires a relative path).
6. Deploy, then add `eventmedia.asia` as a custom domain.

## Before launch

- Add the preferred email address and contact/enquiry link.
- Confirm final service wording and any client/project credits.
- Check the live layout on desktop, tablet and mobile.
- Confirm the custom domain and HTTPS after Cloudflare deployment.

This is a plain static HTML/CSS/JS site. No framework, package installation or build step is needed.
