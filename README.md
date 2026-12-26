# cvpr27

Static site for the 2nd Workshop on **Physical AI: Understanding and Building the Physical World**, held as a half-day workshop in conjunction with **CVPR 2027** in Seattle, WA.

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The site is plain HTML/CSS/JS — no build step required. It deploys to GitHub Pages via `.github/workflows/static.yml`.

## File layout

```
index.html               # Workshop homepage
challenge.html           # PhysAI 2027 Three-Track Challenge page
poster.html              # Printable A4 promo poster (with 3-track challenge)
poster_wo_challenge.html # Printable A4 promo poster (workshop overview only)
styles.css               # All styles (no framework)
data.js                  # Speaker & organizer lists (edit to update people)
script.js                # Renders speaker/organizer cards and hero point cloud
assets/
  organizers/            # Organizer profile photos (12 organizers)
  speakers/              # Confirmed invited-speaker profile photos (8 speakers)
  sponsors/              # Sponsor logos
```

## Updating people

Edit `data.js` to add/remove speakers or organizers. The `photo` field is a relative path under `assets/`; if the file is missing or fails to load the renderer falls back to a colored placeholder with the person's initials.
