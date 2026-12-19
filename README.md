# Group_13-CS-Project-DrugScanner
# Drug Scanner App

> A web app that helps people check medicine packs in Cameroon, and helps authorities receive reports of products that could not be verified.

**Status:** in development. This is a six-week student prototype. It is not an official or finished product.

## Overview

Drug Scanner App is a mobile-friendly web application. A person scans the barcode or QR code on a medicine pack with the phone camera. The app looks the code up in a database that we build from Cameroon's list of authorized medicines (DPML), then shows the drug's details and a clear result.

If a drug cannot be verified, the person can report it with their GPS location, photos and the place where it was bought. Each report appears as a red pin on a map in a protected dashboard for authorities.

## Why we are building this

Unregistered, substandard and falsified medicines are a recognized public-health problem worldwide, and ordinary people have almost no quick way to check the pack in their hand. We want to give people a simple first check, and give authorities a stream of location-based leads to investigate.

## What the app is, and what it is not

- It is an **early-warning tool**.
- It is **not** a judge. It never tells the user that a drug is "genuine" or "fake".
- It cannot prove that a medicine is counterfeit. Only laboratories and the manufacturer can.
- It does not replace the advice of a pharmacist or a doctor.

## Planned features

- Camera scanning of barcodes, QR codes and GS1 DataMatrix codes, plus manual code entry
- Drug information: name, active ingredient, strength, form, manufacturer, country of manufacture, intended users, side effects and warnings
- Expiry check, from the code when it contains a date, or typed by the user
- Clear results: match found, could not verify, expired or reported
- Packaging checklist with reference photos
- Report form with GPS location, photos and place of purchase
- Red-pin map and a login-protected dashboard for authorities
- French and English interface

## Results shown to the user

| Result | Meaning |
|---|---|
| Match found (green) | The code matches a drug in our database. |
| Could not verify (amber) | The code is not in our database. This does not mean the drug is fake. |
| Expired (red) | The pack is past its expiry date. |
| Reported (red) | Other users reported this product. |

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | React with Vite (JavaScript) |
| Scanning | html5-qrcode (ZXing as a backup) |
| Backend and database | Supabase (PostgreSQL, Auth, Storage) |
| Map | Leaflet with OpenStreetMap |
| Translation | i18next (English and French) |
| Hosting | Vercel or Netlify |

## Getting started

You need Node.js (LTS version), Git and a Supabase project.

```bash
git clone https://github.com/[YOUR-GITHUB-USERNAME]/drug-scanner-app.git
cd drug-scanner-app
npm install
```

Create a file named `.env.local` in the project root:

```
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-public-anon-key
```

Start the development server:

```bash
npm run dev
```

Never commit `.env.local` or the Supabase service role key. Phone cameras work in the browser only on HTTPS pages, so test scanning on a deployed preview link or on localhost.

## Project structure

```
drug-scanner-app/
  src/
    components/   Scanner, ResultCard, ReportForm, MapView, ChecklistCard
    pages/        Home, Result, DrugDetails, Report, History, admin/
    lib/          supabaseClient, parseCode, verify, clusters
    i18n/         en.json, fr.json
  docs/           project documentation
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Database](docs/DATABASE.md)
- [Features](docs/FEATURES.md)
- [Team roles](docs/TEAM_ROLES.md)
- [Roadmap](docs/ROADMAP.md)
- [Limitations](docs/LIMITATIONS.md)
- [Contributing](CONTRIBUTING.md)

## Team

We are a team of first-year ICT students building this as a course project, supervised by [SUPERVISOR NAME] at [SCHOOL NAME]. Our roles are described in [docs/TEAM_ROLES.md](docs/TEAM_ROLES.md).

## Disclaimer

This app gives general information and an early check only. It cannot prove that a medicine is genuine or fake. A result of "could not verify" does not mean a product is counterfeit. If you are unsure about a medicine, do not take it, and ask a pharmacist or a doctor.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
