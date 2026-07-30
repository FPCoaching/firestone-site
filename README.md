# Firestone Physique Coaching — Site Redesign

Redesigned homepage + application form for firestonephysiquecoaching.com, matching the brand
system used in the meal-builder app and the client guide PDFs (Big Shoulders Display headlines,
Newsreader body copy, IBM Plex Mono labels, gold-to-red gradient accent).

## Before deploying

- **Netlify Forms**: this form uses `data-netlify="true"`. Forms must be enabled for this specific
  Netlify site (Site settings → Forms) for submissions to be captured. It's currently off on the
  live firestonephysiquecoaching site.
- **FAQ answers**: the four FAQ questions are carried over from the live site, but the answers are
  placeholders marked `<!-- TODO -->` in `index.html` — the original answers weren't visible in the
  scrape (they were collapsed). Fill those in before publishing.
- **Testimonial photos**: `assets/testimonial-*.jpg` are cropped from a screenshot of the live site,
  not the original source images. Swap in the original files if you have them for better quality.

## Deploying

This repo has no git remote yet. Add it in GitHub Desktop ("Add Local Repository"), create the
GitHub repo from there, and push. To publish to Netlify, drag the folder into the Netlify dashboard
the same way the current site is deployed, or connect this repo to Netlify for git-based deploys.
