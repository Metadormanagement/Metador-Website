# Metador Management website

The `site/` folder is the original ChatGPT-built website, saved from
https://metadormanagement.limjoshuadaniel.chatgpt.site/ and published as-is
to GitHub Pages. Every push to `main` redeploys it automatically.

## Files still to add (download from the original site, same names)

Videos -> `site/videos/`
- hero-training.mp4, hex-honor-wukong-temple.mp4, international-highlights.mp4,
  king-max-feature.mp4, fire-cage-rage.mp4, phuket-training-1.mp4, phuket-training-2.mp4

Images -> `site/images/`
- max-hero.webp, justine-close-range.webp, justine-fight-night.webp, justine-knee.webp,
  justine-striking.webp, justine-weigh-in.webp, hex-honor-wukong-poster.webp,
  international-highlights-poster.webp

Images -> `site/images/phuket/`
- camp-video-1-poster.webp, camp-video-2-poster.webp

Images -> `site/images/fire-cage-rage/`
- video-poster.webp

## Known limitation
The enquiry form posts to `/api/enquiries`, which only existed on ChatGPT's
servers. On GitHub Pages it will show an error until it's connected to a form service.
