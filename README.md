# Yelp Camp

A small campground discovery and trip-planning demo. Browse, search and filter four fictional campsites, read sample reviews and save a personal shortlist. The shortlist stays in your browser. Listings are not real or bookable, and there is no account, backend or tracking.

## Run locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1`, then open `http://127.0.0.1:8000/`. No package install is required.

## Check the main flow

Open `http://127.0.0.1:8000/smoke.html` in a fresh browser profile. It exercises initial results, search, combined filters, reset, save, reload persistence, and removal. The smoke page resets this demo's saved shortlist on that origin.
