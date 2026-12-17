[English](README.md) | [Čeština](README.cs.md)

# busybrain-redesign

Preview of a redesigned website for Busy Brain Coach, the ADHD coaching practice of Irena Stika (current site: https://www.busybrain.coach/).

This is a static design preview, not the live site. It is published on GitHub Pages so it can be reviewed in a browser. Every page carries a `noindex, nofollow` robots tag so search engines do not list it.

## What it contains

- `index.html`: home page
- `about.html`: what ADHD coaching is
- `about-me.html`: about Irena
- `faq.html`: the 13 questions from the current site
- `contact.html`: discovery call, LinkedIn and client reviews

## How it is built

- Plain HTML and CSS, with one small script (`site.js`) for the mobile menu toggle.
- Fonts (Bricolage Grotesque, Nunito Sans) are stored in `fonts/`.
- Photos and certification badges load from the current site's Squarespace image server. Icons load from the Phosphor icon stylesheet on unpkg.
- Content comes from the current busybrain.coach pages. No prices, contact details or claims were added that are not on the current site.

## Viewing locally

Open `index.html` in a browser. No build step or server is needed.

## Limitations

- Images depend on the current Squarespace site. If that site is closed, the images stop loading.
- Booking links go to the existing CoachVantage discovery-call page.
- All content and photos belong to Irena Stika. This repository has no licence, so no reuse rights are granted.
