# ADTC Academy Website — Ready-to-Run Version

## Files
- `index.html` — main school website (home, about, leadership, gallery, admissions, fees, documents, contact)
- `application-form.html` — printable Admission Application Form (open it and click "Print / Save as PDF")
- `admin.html` — local content editor (no coding needed)
- `content.js` — current website data/content (edit via admin.html, or directly)
- `images/` — school photographs and logo
- `documents/` — official school certificates (Society Registration, Recognition Certificates, Building & Fire Safety, Water Test Report) shown in the "School Documents" section

## Run the website
1. Open Terminal in this folder.
2. Run:
   `python3 -m http.server 8000`
3. Open:
   `http://localhost:8000/`

## Open the admin editor
Go to:
`http://localhost:8000/admin.html`

The admin editor is a static/offline editor. After editing, click **Download Updated content.js**, then replace the old `content.js` in the website folder with the downloaded file. It now also lets you edit the Principal's & Director's photos, the Fee Structure table and the School Documents list.

## Adding more gallery photos or documents later
- Drop new photos into `images/` and add an entry to the `gallery` list in `content.js` (or use admin.html). Please don't reuse a photo already in the gallery list — each entry should point to a different file.
- Drop new PDFs into `documents/` and add an entry to the `documents.items` list in `content.js` (or use admin.html).

## Important
The admission enquiry form (online, on the homepage) uses FormSubmit and therefore needs internet access when a visitor submits it. The school email configured in the current content is `brajpalsingh0107@gmail.com`. The printable Application Form (`application-form.html`) works fully offline — it's meant to be printed or saved as a PDF and submitted physically at the school office.
