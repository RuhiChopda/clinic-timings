# Clinic Timings (Tamil / English)

A mobile-friendly web page for 6 local clinics.

## Features
- Doctor timings for each clinic, with an expandable full-week table
- "Open now / Closed" badge, calculated in India time (Asia/Kolkata) and refreshed every 30 seconds
- Google Maps link for each clinic (no API key needed)
- Tamil / English language switch, remembered with localStorage
- Mobile-first layout, large tap targets, light and dark mode

## Tech
Plain HTML, CSS and JavaScript in a single file (`index.html`). No build step.

## Run locally
Open `index.html` in a browser.

## Deploy (GitHub Pages)
1. Push this folder to a public GitHub repository.
2. Go to Settings > Pages, choose the `main` branch and the `/ (root)` folder, then save.
3. Your live link will be `https://<your-username>.github.io/<repo-name>/`.

## Editing clinic data
Change the `CLINICS` array in `index.html`. Each clinic has English and Tamil names, doctor, address and weekly timings.

Note: the clinics and timings are sample data.
