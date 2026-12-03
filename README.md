# UHMRS Case Study

A static HTML case study of the USIU Hostel Maintenance Reporting System. Open `index.html` in a browser to read it.

## CI pipeline

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pushes to `main` and `develop`, and on pull requests to `main`.

| Stage | What it does |
| --- | --- |
| Checkout | Fetches the code |
| Lint | Checks the HTML with HTMLHint |
| Test | Validates the pages with html-validate |
| Build | Copies the site into `dist/` and uploads it as an artifact |
