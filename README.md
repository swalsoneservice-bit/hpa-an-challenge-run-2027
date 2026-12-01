# HPA-AN CHALLENGE RUN 2027 — Results Website

A lightweight GitHub Pages race-results website built with **three files only**:

- `index.html` — responsive results website, styling, search, rankings and certificate design
- `results.csv` — runner data (replace this template with the official results)
- `README.md` — setup and update guide

## Features

- Hpa-An inspired visual theme: limestone mountain silhouettes, Zwegabin Mountain, Kyauk Ka Lat and Thanlwin River references, with the event's cyan / coral / orange jersey palette.
- The supplied event jersey and medal photographs are embedded inside `index.html`, so no separate image assets folder is needed.
- Search every runner by BIB number or name.
- Category filter for multi-distance events.
- Male Top 5, Female Top 5 and combined Top 5 views.
- Automatic overall and gender rankings calculated from finish time **within each category**. Ties share the same rank.
- Individual finisher certificate preview with Print / Save as PDF.
- Mobile-friendly layout.

## `results.csv` format

Keep the first row as the header:

```csv
BIB,Name,Gender,Category,Duration
101,EXAMPLE RUNNER,Male,10Km,0:45:32
102,EXAMPLE RUNNER,Female,10Km,0:52:14
```

Required columns: `BIB`, `Name`, `Gender`, `Category`, `Duration`.

- `Gender` should be `Male` or `Female` (also accepts `M` / `F`).
- `Duration` accepts `HH:MM:SS` or `MM:SS`.
- Use a consistent category label for each race distance, such as `5Km`, `10Km`, `21Km`.
- You may add extra CSV columns; the website ignores columns it does not need.
- Rankings are calculated separately within each category. If all runners are in one category, rankings are overall for that category.

## Publish with GitHub Pages

1. Create a **Public** repository on GitHub, for example `hpa-an-challenge-run-2027`.
2. Upload these three files to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. After GitHub Pages finishes publishing, open the URL shown in the Pages settings.

## Update race results later

1. Open `results.csv` in your repository.
2. Click the pencil (Edit) button.
3. Replace the sample rows with the official participant data, keeping the header unchanged.
4. Commit the changes. The website will load the latest CSV automatically.

## Certificate printing

Open a runner's result and choose **VIEW CERTIFICATE**. Click **PRINT / SAVE AS PDF**. In the print dialog, choose landscape orientation and enable background graphics if available.

## Important

- The template CSV contains sample rows only. Replace them before publishing official results.
- This is a static public results website. Do not place private information such as phone numbers, email addresses, NRC/passport numbers or payment details in `results.csv`.
- The event date, organizer signatory name and final official event wording can be updated in `index.html` once confirmed.
