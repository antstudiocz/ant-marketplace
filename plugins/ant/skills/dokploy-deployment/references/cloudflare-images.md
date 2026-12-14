# Cloudflare Image Transformations

Trace a representative image from its source through the application helper or framework loader to the rendered page. Check existing optimizers such as Astro's asset pipeline or Next.js Image. Choose one transformation step per image. Keep the existing path if no integration exists and only deployment configuration is authorized.

Ask for a separate **yes/no** before enabling transformations unless already decided. R2 storage alone establishes neither consent nor support. Verify the serving hostname routes through Cloudflare, the [transformation URL interface](https://developers.cloudflare.com/images/optimization/transformations/url/) is enabled and [source origins](https://developers.cloudflare.com/images/optimization/transformations/sources/) allow the intended media. Check billing implications. Changing a zone, DNS or paid settings requires its own authority.

## Application settings

Use only keys the project reads. The following example describes an application's URL helper. Cloudflare does not read these environment variables. Allowlist only the public toggle and transformation host in the [rendering configuration](workflow.md#environment-and-validation). Keep Cloudflare and storage credentials out of this path.

| Effective `CF_IMAGE_TRANSFORM` | Effective `CF_IMAGE_ORIGIN` | Result |
| --- | --- | --- |
| False or unset | Empty | Keep original URLs. |
| True | Empty | Rewrite eligible absolute HTTP(S) sources via `/cdn-cgi/image/` on the page host. Leave relative paths unchanged. |
| Any, including false | Valid explicit origin | Serve transformations from that origin. Relative sources resolve there, so confirm that the original path exists on that host. |

Use an approved HTTPS transformation host and public raster sources only. Keep private or signed URLs, SVGs, `data:`, `blob:` and already transformed URLs out of this rewrite. Test the URL builder offline with a synthetic signed source (never fetch it) to verify credentials and query tokens cannot enter transformation URLs. If public-only inputs or this safeguard remain unverified, block activation and flag any existing exposure without displaying the URL.

## Verify the result

- Match requested widths to rendered dimensions and device pixel ratios. Reserve layout space with image dimensions. Use a bounded set of width candidates in `srcset`, accurate `sizes` and a usable `src`. For example, `/cdn-cgi/image/width=640,quality=82,format=auto,fit=cover/https://media.example.com/photo.jpg` requests a negotiated format. Choose quality and fit for the actual layout and add height for an intentional crop.
- Test mobile and desktop pages. Check the browser's `currentSrc` and network request after hydration. Confirm a successful GET returns a decodable image with the expected content type and pixel dimensions. Compare against a larger original to prove resizing. Settings or HTTP status alone cannot prove optimization.
- On failure, check the original, host routing, permitted sources and [Cloudflare diagnostics](https://developers.cloudflare.com/images/reference/troubleshooting/), including `Cf-Resized` errors. Keep the original path available. To disable the example integration, set the flag to false **and** clear the origin. Check `VITE_CF_IMAGE_TRANSFORM` and `VITE_CF_IMAGE_ORIGIN` fallbacks if present. Redeploy or rebuild according to the reader and verify original URLs load again.
