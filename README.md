# OYO Concession Stand Application

A browser-based application form for OYO little league concession stand sign-up. Runs entirely in the browser—no data is sent to any server. Users fill out the form, sign, and download a PDF to submit.

## Features

- **Local PDF generation** — Uses [pdf-lib](https://pdf-lib.js.org/) to create PDFs in the browser
- **Digital signature** — Capture signatures with [Signature Pad](https://github.com/szimek/signature_pad)
- **FAQ modal** — In-form FAQ about concession stand work
- **Form validation** — Required fields and basic formatting checks
- **Privacy** — All data stays on the user’s device

## Usage

1. Open `home.html` in a modern web browser (or host the files on a web server).
2. Fill out the form and sign in the signature area.
3. Click **Download PDF** to generate and save the application.
4. Submit the PDF per your league’s instructions (e.g. email).

## Files

| File | Description |
|------|-------------|
| `home.html` | Main form and app logic |
| `pdf-lib.min.js` | PDF generation library |
| `signature_pad.min.js` | Signature capture library |

## Hosting (e.g. WordPress / LeagueApps)

The form is static HTML/JS. Upload all files to the same directory on your web host. Create a page that loads `home.html` (or link directly to it). For WordPress, your site admin can upload the folder and link to the form from a menu or from LeagueApps.

## Admin / testing

The app includes optional, password-protected admin tools for testing (fill test data, preview JSON, self-test, layout samples). The password is set by the organization and is not stored in this repo.

## Contact

For questions about the concession stand or this form, contact your league’s concessions manager (e.g. OYO Concessions: oyoconcessions@att.net).
