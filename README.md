# Singing Hill Farm

Website for [Singing Hill Farm](https://singinghillfarm.com), a 120-acre family farm in the Irish Hills of Michigan that raises sheep for freezer meat and breeding stock. Built and maintained since April 2025 in collaboration with the farm's owner.

**Live site:** https://singinghillfarm.com

## Pages

| Page | File |
| --- | --- |
| Home (photo slideshow) | `index.html` |
| About the farm and family | `about.html` |
| Our Flock | `our-flock.html` |
| Reserve Now (reservation form) | `reserve-now.html` |
| FAQ (with video) | `faq.html` |
| Contact (contact form) | `contact.html` |
| Not found | `404.html` |

## How it's built

- Static HTML, CSS and JavaScript: one stylesheet per page, plus shared styles in `style.css`.
- Reusable sections (FAQ and footers) in `components/`; text strings in `locales/en.json`.
- Photos and videos in `public/`.
- Reservation and contact forms are embedded Google Forms, so the site stores no visitor data itself.
- Responsive layout for phones, tablets and desktop.
- Served over HTTPS behind Cloudflare.

## Running locally

No build step is needed. Serve the folder with any static server and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Notes

- `google6572219eeb36beaf.html` verifies the site with Google Search Console. Keep it at the root.
- Planned cleanup: compress the large photos and videos, remove unused dependencies from `package.json`, and tidy the CSS.
