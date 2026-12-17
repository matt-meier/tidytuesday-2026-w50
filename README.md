# 100 Years of Time Person of the Year (1927-2026)

Interactive, mobile-first static Data App built for TidyTuesday 2026 Week 50 and designed for GitHub Pages hosting and Tableau Public embedding.

## Files Included

- `index.html`: Self-contained HTML, CSS, and vanilla JavaScript application (zero Tableau Extensions API dependencies, zero external JS bundles).
- `data.json`: Compact, schema-validated static dataset compiled directly from `clean_table.csv` (106 selections across 100 consecutive editions, 1927-2026, zero PII).
- `serve.py`: Optional local HTTP preview server for Windows/macOS testing (`py serve.py` -> `http://127.0.0.1:8080/`). Not required on GitHub Pages.

## Verified Metrics & Role Taxonomy

All headline figures, matrix tiles, and 1927-1976 vs. 1977-2026 comparisons are computed directly from `clean_table.csv` using 9 mutually exclusive primary role categories grounded in each row's Wikipedia `notes`:

| Role Category | 1927-1976 (n=52) | 1977-2026 (n=54) | Shift | Century Total (n=106) |
|---|---:|---:|---:|---:|
| Heads of State & Gov | 27 (51.9%) | 23 (42.6%) | -4 | 50 (47.2%) |
| Public Officials | 8 (15.4%) | 5 (9.3%) | -3 | 13 (12.3%) |
| Business & Tech | 2 (3.8%) | 8 (14.8%) | +6 | 10 (9.4%) |
| Activists & Movements | 3 (5.8%) | 6 (11.1%) | +3 | 9 (8.5%) |
| Collective & Concepts | 3 (5.8%) | 5 (9.3%) | +2 | 8 (7.5%) |
| Military & Defense | 4 (7.7%) | 1 (1.9%) | -3 | 5 (4.7%) |
| Arts, Culture & Society | 2 (3.8%) | 2 (3.7%) | 0 | 4 (3.8%) |
| Science & Health | 2 (3.8%) | 2 (3.7%) | 0 | 4 (3.8%) |
| Religious Leaders | 1 (1.9%) | 2 (3.7%) | +1 | 3 (2.8%) |


## Desktop Co-Honoree Split Cells

On the `1201 x 741` px desktop 10 x 10 matrix, the 6 co-honoree years (1937, 1972, 1983, 1998, 2020, and 2022) display concise surname labels (`Chiang / Soong`, `Nixon / Kissinger`, `Reagan / Andropov`, `Clinton / Starr`, `Biden / Harris`, `Zelenskyy / Spirit of Ukr.`) so every tile renders with zero ellipsis. Mobile cards, desktop hover pills, and click/tap detail pop-ups always display full honoree names.

## Deploy to GitHub Pages

1. Create a **Public** GitHub repository (for example, `time-person-of-the-year-100`).
2. Upload `index.html` and `data.json` to the root of the `main` branch.
3. Open **Settings -> Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Visit `https://<your-username>.github.io/<repo-name>/` on desktop and mobile to confirm live rendering.

## Embed in Tableau Public

1. In Tableau Desktop or Tableau Public Desktop, create a fixed-size dashboard (`1201 x 741` px desktop canvas) plus a **Phone Device Layout**.
2. Drag a **Web Page** object onto the dashboard, paste your `https://<your-username>.github.io/<repo-name>/` URL, and set outer padding to `0`.
3. Publish via **Save to Tableau Public As** and verify the live link in a signed-out private browser tab.
