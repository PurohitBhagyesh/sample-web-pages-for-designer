# Personal Page Template

A responsive, single-page personal portfolio template built with plain HTML, CSS, and JavaScript. It includes About, Work, and Contact sections, a keyboard- and touch-friendly photo carousel, scroll-aware navigation, and a back-to-top button.

## Contents

- [Run locally](#run-locally)
- [Make it yours](#make-it-yours)
- [Files](#files)
- [Publish](#publish)

## Run locally

No build step or package installation is required. From the repository root, start a static web server:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Make it yours

Edit `index.html` to replace the sample name, biography, location, interests, skills, work cards, and contact links. Update the styles and colors in `styles.css`; carousel and navigation behavior live in `script.js`.

The page refers to `photo1.jpg` through `photo5.jpg`. Add your own images with those names to the repository root, or change the image paths in `index.html`. Replace the sample email and social links before publishing.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page content and carousel markup |
| `styles.css` | Responsive layout, colors, and visual styles |
| `script.js` | Carousel, navigation highlighting, and footer year |

## Publish

This is a static site and can be hosted on GitHub Pages or another static web host. Set the hosting root to the repository root so the HTML, CSS, JavaScript, and image files resolve together.
